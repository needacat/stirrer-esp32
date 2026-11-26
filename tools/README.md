# tools/

标定与测试脚本放这里，计划：

- `calibrate.py`：串口扫占空比 10%→90%，记录 rpm/电流，生成 NVS 标定表
- `dashboard.py`：读 `/status` JSON，画 rpm/电流/温度曲线
- `ota_push.py`：命令行刷 OTA（curl POST 到 `/update`）
