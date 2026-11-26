# firmware/

ESP32-C3 固件源码放这里（Arduino sketch 目录需与主 .ino 同名，例如 `firmware/Mixer/Mixer.ino`）。

编译（必须带 min_spiffs 才有双 OTA 槽）：

```powershell
arduino-cli compile --fqbn esp32:esp32:esp32c3:PartitionScheme=min_spiffs --build-path $env:TEMP\mixer_build firmware\Mixer
```

见 `../docs/firmware-plan.md`。
