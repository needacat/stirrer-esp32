# 固件方案（ESP32-C3 + 编码器闭环 + Web OTA）

## 1. 目标

1. 一键启停，软启动 1.5 s / 软停 0.5 s（保护碳刷与齿轮，厂家明令"不允许堵转或带载瞬间反转"）。
2. 编码器闭环：设定 rpm → PI 调节 PWM，粘度变化自动补占空比。
3. 三重保护：过流（INA219）、堵转（rpm+电流双判据）、过温（双 NTC）+ 低压停机。
4. **Web OTA**：手机连同一 WiFi，浏览器打开 `http://mixer.local` 上传 .bin。
5. 状态可观测：`/status` 返回 JSON；机身 1 键 + WS2812 灯语。

## 2. 分区与编译（关键，否则 OTA 必定失败）

```powershell
arduino-cli compile --fqbn esp32:esp32:esp32c3:PartitionScheme=min_spiffs `
  --build-path $env:TEMP\mixer_build firmware\Mixer
arduino-cli upload -p COMx --fqbn esp32:esp32:esp32c3:PartitionScheme=min_spiffs `
  --input-dir $env:TEMP\mixer_build
```

- `min_spiffs` = 双 OTA 槽（app0/app1）+ SPIFFS，每槽 ~1.2 MB，够用（预计固件 <900 KB）。
- 默认分区方案只有单 app 槽 → OTA 时报 `Not enough space to begin OTA`。
- Arduino core 3.3.10 **默认不启用 bootloader 自动回滚**：升级失败可能停在半死状态，因此**必须留一份已知良好 .bin**，用 USB 刷回。

## 3. 模块划分

| 模块 | 文件 | 职责 |
|---|---|---|
| 电机控制 | `motor.cpp` | LEDC PWM、编码器 ISR 计数、10 ms 周期 PI、软启停斜坡 |
| 安全 | `safety.cpp` | INA219 采样、NTC 换算、阈值判定、FAULT 锁存与恢复 |
| 人机 | `ui.cpp` | 按键（短按启停 / 长按 3 s 配网）、WS2812 灯语 |
| 网络 | `net.cpp` | WiFi 连接（NVS 存 SSID/密码）、`WebServer`、mDNS、`/status` `/update` `/start` `/stop` |
| 存储 | `store.cpp` | NVS 命名空间 `mixer`：标定表、运行统计（累计秒数/次数）、WiFi 凭据 |
| 主程序 | `Mixer.ino` | 状态机调度 |

## 4. 状态机

```
IDLE ──按键/HTTP start──▶ SOFT_START(1.5 s 斜坡到目标) ──▶ RUN
RUN  ──按键/HTTP stop──▶ SOFT_STOP(0.5 s 斜坡到 0) ──▶ IDLE
RUN  ──任一保护触发──▶ FAULT（PWM=0，红灯快闪，需长按 2 s 或 /reset 清）
RUN  ──达到 90 s──▶ SOFT_STOP ──▶ IDLE（灯慢闪提示"该歇了"）
```

## 5. 控制参数（起始值，标定后写回 NVS）

| 参数 | 值 |
|---|---|
| PWM 载频 | 20 kHz（LEDC, 8 bit） |
| 控制周期 | 10 ms（编码器计数窗口同周期） |
| 目标 rpm | 默认 420（400–450 可调），范围 200–600 |
| PI 参数起点 | `Kp = 0.35 %/rpm`、`Ki = 0.02 %/(rpm·s)`（先 P 后 I，观察 5 s 内收敛） |
| 占空比限幅 | 0–95%（留 5% 余量，避免升压模块满占空） |
| 软启动 | 0→目标 用 1.5 s 线性斜坡，忽略前 300 ms 的 PI 误差（堵转误判期） |

`counts/转 = 11 × 9.6 ≈ 105.6` → `rpm = Δcounts × 60 / (105.6 × Δt)`；10 ms 窗口下 1 rpm ≈ 0.0176 counts，须用 32 位累加后再除。

## 6. 保护阈值

| 保护 | 判据 | 动作 | 依据 |
|---|---|---|---|
| 过流 | INA219 > 1.8 A 持续 50 ms | 立即 PWM=0，FAULT | 电机堵转 1.3 A，DRV8871 限流 1.5 A |
| 堵转 | rpm < 50 **且** I > 0.9 A 持续 200 ms | SOFT_STOP → FAULT | 双判据避免"低速大扭矩"误判 |
| 编码器失效 | PWM > 20% 但 500 ms 无计数 | 停机报错 | 线松/霍尔烧 |
| 电机过温 | NTC > 70 °C | 转速降到 40% | PVC 软化 70–80 °C |
| 电机超温 | NTC > 85 °C | 停机 | 留 15 K 余量 |
| 电芯过温 | NTC > 45 °C | 停机 | 18650 老化加速 |
| 低压 | Vbat < 3.4 V | 停机（不可自恢复，需充电） | 保护板过放点 2.4 V，提前 1 V 停 |
| 单次超时 | 连续运行 90 s | 自动停 | 工作制 60/20 |

## 7. OTA 与网络

- `WiFi.mode(WIFI_STA)`，从 NVS 读 SSID/密码；连不上则开 AP `Mixer-XXXX` 配网页。
- `MDNS.begin("mixer")` → `http://mixer.local`。
- 页面：`/`（启停 + 转速滑块 + 实时 rpm/电流/温度）、`/status`（JSON）、`/update`（`Update.h` 流式写入，`UPLOAD_FILE_END` 后 `ESP.restart()`）。
- 上传时先停电机（`/update` 处理器里强制 IDLE），避免刷写期间电机失控。
- 升级后 `/status` 里 `"ver"` 字段回读，供确认。

## 8. 代码骨架（关键片段）

```cpp
// motor.cpp —— 编码器 ISR（A 相上升沿读 B 相判向）
static volatile int32_t g_counts = 0;
void IRAM_ATTR encISR() {
  g_counts += (digitalRead(PIN_ENC_B) == digitalRead(PIN_ENC_A)) ? 1 : -1;
}

// motor.cpp —— 10 ms 控制节拍（主 loop 里 millis 驱动，不额外开任务）
void motorTick() {
  int32_t c = g_counts; g_counts = 0;
  float rpm = c * 60.0f / (COUNTS_PER_REV * 0.01f);
  float err = targetRpm - rpm;
  integ = constrain(integ + err * KI * 0.01f, 0.0f, 95.0f);
  float duty = constrain(err * KP + integ, 0.0f, 95.0f);
  ledcWrite(PWM_CH, (uint32_t)(duty * 255 / 100));
}

// net.cpp —— OTA 处理
server.on("/update", HTTP_POST,
  [](){ server.send(200, "text/plain", Update.hasError() ? "FAIL" : "OK"); ESP.restart(); },
  [](){ HTTPUpload& u = server.upload();
        if (u.status == UPLOAD_FILE_START) { motorStop(); Update.begin(UPDATE_SIZE_UNKNOWN); }
        else if (u.status == UPLOAD_FILE_WRITE) Update.write(u.buf, u.currentSize);
        else if (u.status == UPLOAD_FILE_END) Update.end(true); });
```

## 9. 标定流程（首次上机）

1. 台架固定电机（先不装管），空载扫占空比 10%→90%，每档稳 3 s，记录 rpm → 得 9 点表。
2. 装 φ35 桨进 300 mL 水 + 30 g 蛋白粉，同样扫一遍，得"带载表"。
3. 两表都写进 NVS；PI 用带载表做前馈初值。
4. 记录各档电流，确认峰值 <1.8 A。

## 10. 测试计划

| # | 测试 | 通过标准 |
|---|---|---|
| T1 | 空载启停 20 次 | 每次都能起转，无异响 |
| T2 | 300 mL 蛋白粉搅 60 s | 无结块、无明显气泡、rpm 稳定在 ±20 |
| T3 | 结块模拟（一坨 20 g 粉） | 触发堵转保护或自动降速通过，不烧管 |
| T4 | 手指捏轴堵转 | 200 ms 内 FAULT，灯快闪 |
| T5 | 连续 5 min（60/20 循环） | 壳温 <55 °C，无降速 |
| T6 | 断电重启 | 标定表与统计保留 |
| T7 | OTA 升级 | `mixer.local/update` 上传成功，重启后 `ver` 变化 |
| T8 | 电池放到 3.4 V | 停机且不可自恢复 |
