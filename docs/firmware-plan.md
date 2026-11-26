# 固件方案（ESP32-C3 + 编码器闭环 + Web OTA）

> v3：删除 INA219 后，电流相关逻辑改为「占空比 + 编码器转速 + nFAULT」推断。

## 1. 目标

1. 一键启停，软启动 1.5 s / 软停 0.5 s（保护碳刷与齿轮，厂家明令"不允许堵转或带载瞬间反转"）。
2. 编码器闭环：设定 rpm → PI 调节 PWM，粘度变化自动补占空比。
3. 保护：堵转（duty+rpm 双判据）、驱动故障（nFAULT）、过温（双 NTC）、低压（ADC）、单次超时。
4. **Web OTA**：手机连同一 WiFi，浏览器打开 `http://mixer.local` 上传 .bin。
5. 状态可观测：`/status` 返回 JSON；机身 1 键 + WS2812 灯语。

## 2. 分区与编译（关键，否则 OTA 必定失败）

```powershell
arduino-cli compile --fqbn esp32:esp32:esp32c3:PartitionScheme=min_spiffs `
  --build-path $env:TEMP\mixer_build firmware\Mixer
arduino-cli upload -p COMx --fqbn esp32:esp32:esp32c3:PartitionScheme=min_spiffs `
  --input-dir $env:TEMP\mixer_build
```

- `min_spiffs` = 双 OTA 槽（app0/app1），每槽 ~1.2 MB，预计固件 <900 KB。
- 默认分区只有单 app 槽 → OTA 时报 `Not enough space to begin OTA`。
- Arduino core 3.3.10 **默认不开** bootloader 自动回滚 → **必须留一份已知良好 .bin**，USB 可刷回。

## 3. 模块划分

| 模块 | 文件 | 职责 |
|---|---|---|
| 电机控制 | `motor.cpp` | LEDC PWM、编码器 ISR 计数、10 ms 周期 PI、软启停斜坡 |
| 安全 | `safety.cpp` | ADC 测电池电压、NTC 换算、堵转推断、nFAULT 监控、FAULT 锁存 |
| 人机 | `ui.cpp` | 按键（短按启停 / 长按 3 s 配网）、WS2812 灯语 |
| 网络 | `net.cpp` | WiFi（NVS 存 SSID/密码）、`WebServer`、mDNS、`/status` `/update` `/start` `/stop` |
| 存储 | `store.cpp` | NVS 命名空间 `mixer`：标定表、分压修正系数、累计转数、WiFi 凭据 |
| 主程序 | `Mixer.ino` | 状态机调度 |

## 4. 状态机

```
IDLE ──按键/HTTP start──▶ SOFT_START(1.5 s 斜坡) ──▶ RUN
RUN  ──按键/HTTP stop──▶ SOFT_STOP(0.5 s) ──▶ IDLE
RUN  ──任一保护触发──▶ FAULT（PWM=0，红灯快闪，需长按 2 s 或 /reset 清）
RUN  ──达到 90 s──▶ SOFT_STOP ──▶ IDLE（灯慢闪提示"该歇了"）
```

## 5. 控制参数（起始值，标定后写回 NVS）

| 参数 | 值 |
|---|---|
| PWM 载频 | 20 kHz（LEDC, 8 bit） |
| 控制周期 | 10 ms（编码器计数窗口同周期） |
| 目标 rpm | 默认 420，范围 200–600 |
| PI 起点 | `Kp = 0.35 %/rpm`、`Ki = 0.02 %/(rpm·s)` |
| 占空比限幅 | 0–95%（留余量，避免升压模块满占空） |
| 软启动 | 0→目标 1.5 s 线性斜坡，前 300 ms 不参与堵转判定 |

`counts/转 = 11 × 9.6 ≈ 105.6` → `rpm = Δcounts × 60 / (105.6 × Δt)`；10 ms 窗口下 1 rpm ≈ 0.0176 counts，必须 32 位累加后再除。

## 6. 保护阈值

| 保护 | 判据 | 动作 |
|---|---|---|
| **堵转** | `duty ≥ 40%` 且 250 ms 内 `rpm < 60` | SOFT_STOP → FAULT |
| **卡死** | `duty ≥ 95%` 且 rpm 三个周期不涨（偏差仍在扩大） | 停机 → FAULT |
| **驱动故障** | nFAULT 低（过流/过温/欠压，DRV8871 硬件判定） | 立即 PWM=0 → FAULT |
| 编码器失效 | `duty > 20%` 但 500 ms 无计数 | 停机报错（线松/霍尔烧） |
| 电机过温 | NTC > 70 °C | 转速降到 40% |
| 电机超温 | NTC > 85 °C | 停机 |
| 电芯过温 | NTC > 45 °C | 停机 |
| 低压 | Vbat < 3.4 V（ADC 分压） | 停机，不可自恢复 |
| 单次超时 | 连续运行 90 s | 自动停 |

> 没有 INA219 后，"过流"不再由固件判定，改由 **DRV8871 硬件限流（39 kΩ≈1.5 A）+ nFAULT + 热关断**承担；固件只做"从转速行为推断堵转"。这是安全性不降、可观测性降一档的取舍。

## 7. ADC 采样（电池电压 + 双 NTC）

```cpp
// 分压 1:2，走 eFuse 校准
static float readVbat() {
  uint32_t mv = analogReadMilliVolts(PIN_VBAT);   // 多次平均更好
  return mv * 2.0f * vbatK;                       // vbatK 默认 1.0，校准后写 NVS
}

// NTC B3950 换算（10k 上拉，NTC 在下）
static float ntcTempC(int adcMv) {
  float r = 10000.0f * adcMv / (3300.0f - adcMv);  // NTC 阻值
  float t = 1.0f / (1.0f/298.15f + logf(r/10000.0f)/3950.0f) - 273.15f;
  return t;
}
```

采样节奏：500 ms 一次（不必更快），8 次滑动平均。

## 8. OTA 与网络

- `WiFi.mode(WIFI_STA)`，从 NVS 读凭据；连不上则开 AP `Mixer-XXXX` + 配网页。
- `MDNS.begin("mixer")` → `http://mixer.local`。
- 页面：`/`（启停 + 转速滑块 + 实时 rpm/电压/温度）、`/status`（JSON）、`/update`（`Update.h` 流式写入，结束后 `ESP.restart()`）。
- `/update` 处理器**先强制 IDLE**，避免刷写期间电机失控。
- 升级后 `/status` 回读 `"ver"` 确认。

## 9. 代码骨架（关键片段）

```cpp
// 编码器 ISR（A 相边沿读 B 相判向）
static volatile int32_t g_counts = 0;
static volatile uint32_t g_stallMs = 0;
void IRAM_ATTR encISR() {
  g_counts += (digitalRead(PIN_ENC_B) == digitalRead(PIN_ENC_A)) ? 1 : -1;
  g_stallMs = millis();
}

// 10 ms 控制节拍
void motorTick() {
  int32_t c = g_counts; g_counts = 0;
  float rpm = c * 60.0f / (COUNTS_PER_REV * 0.01f);
  totalRevs += fabsf(c) / COUNTS_PER_REV;          // 碳刷/齿轮寿命按转数累计
  float err = targetRpm - rpm;
  integ = constrain(integ + err * KI * 0.01f, 0.0f, 95.0f);
  duty  = constrain(err * KP + integ, 0.0f, 95.0f);
  ledcWrite(PWM_CH, (uint32_t)(duty * 255 / 100)); // duty 是百分数

  if (state == RUN && millis() - startMs > 300) {
    if (duty >= 40.0f && rpm < 60.0f) stallMs += 10; else stallMs = 0;
    if (stallMs >= 250) trip(FAULT_STALL);
  }
}

// nFAULT 监控（DRV8871 开漏输出）
void IRAM_ATTR nfaultISR() { if (digitalRead(PIN_NFAULT) == LOW) g_faultFlag = true; }
```

## 10. 标定流程（首次上机）

1. 台架固定电机（不装管），空载扫 duty 10%→90%，每档稳 3 s，记 9 点 rpm 表。
2. 装 φ35 桨进 300 mL 水 + 30 g 蛋白粉，再扫一遍，得"带载表"。
3. 两表写 NVS；PI 用带载表做前馈初值。
4. 记录各档 duty，确认稳态 duty <70%（说明还有余量）。
5. **电压校准**：万用表测 Vbat，与 `readVbat()` 对比，差 >50 mV 就写 `vbatK = 实测/读数`。

## 11. 测试计划

| # | 测试 | 通过标准 |
|---|---|---|
| T1 | 空载启停 20 次 | 每次都能起转，无异响 |
| T2 | 300 mL 蛋白粉搅 60 s | 无结块、无明显气泡、rpm 稳定 ±20 |
| T3 | 结块模拟（一坨 20 g 粉） | 250 ms 内 FAULT 或自动降速通过，不烧管 |
| T4 | 手指捏轴堵转 | 250 ms 内 FAULT并闪红灯 |
| T5 | 连续 5 min（60/20 循环） | 壳温 <55 °C，无降速 |
| T6 | 断电重启 | 标定表 / 累计转数 / 分压系数保留 |
| T7 | OTA 升级 | `mixer.local/update` 成功，重启后 `ver` 变化 |
| T8 | 电池放到 3.4 V | 停机且不可自恢复（ADC 读数与万用表差 <50 mV） |
| T9 | 拔编码器一根线 | 500 ms 内报"编码器失效"，不乱转 |
