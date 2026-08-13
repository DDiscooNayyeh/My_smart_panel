# My Smart Panel —— ESP32-S3-LCD-EV-Board-2 智能面板工程

基于乐鑫 **ESP32-S3-LCD-EV-Board-2**（4.3" 800×480 触摸屏）的智能控制面板工程，从官方 `smart_panel` 示例独立出来，作为学习与项目开发的基础工程。

## 硬件平台

- 主板：ESP32-S3-LCD-EV-Board-MB v1.5
- 模组：ESP32-S3-WROOM-1-N16R16V（16 MB Flash + 16 MB PSRAM，Wi-Fi + BLE 5）
- 屏幕：4.3" 800×480 RGB565 触摸屏（SUB3 子板，ST7262E43 驱动 + GT1151 触摸）
- 音频：ES8311 Codec + ES7210 4 通道 ADC（双 MEMS 麦克风）+ NS4150 D 类功放（外接扬声器）
- 其他：WS2812C RGB LED、TCA9554 I/O 扩展、CP2102N USB 转串口、双 USB Type-C

## 功能特性

- LVGL 界面：时钟/状态栏、天气、空调、灯光、风扇、湿度、UV、音乐播放、设置、语音、关于等页面（资源存放于 SPIFFS）
- WiFi 连接：SSID/密码在 `main/settings.c` 中配置，首次启动写入 NVS
- 实时天气：QWeather 接口（需在 menuconfig 中填入 `QWEATHER_REQUEST_KEY`）
- SNTP 网络校时
- 离线语音识别：ESP-SR（中文唤醒词 + 英文命令词，模型烧录至 model 分区）与本地音乐播放（esp-audio-player）
- RGB LCD 双缓冲防撕裂（`CONFIG_BSP_LCD_RGB_BOUNCE_BUFFER_MODE`）

## 当前本地改动

- 默认关闭音频初始化（`bsp_extra_codec_init` / `bsp_extra_player_init` / `bsp_audio_poweramp_enable` 已注释）：未接扬声器时避免 I2S/功放报错；接上扬声器后恢复这三行并重新编译即可
- 工程已自包含：`bsp_extra` 组件与 `managed_components` 均已收入工程内，不依赖 esp-dev-kits 目录

## 目录结构

```text
My_smart_panel/
├── main/                  # 应用入口与业务逻辑
│   ├── app/               # WiFi、天气、SNTP、语音识别等
│   ├── ui/                # LVGL 页面
│   ├── lv_fonts/          # 字体
│   ├── icon/              # 图标
│   ├── settings.c/.h      # 系统参数（WiFi 默认值等）
│   └── device.c/.h        # 设备管理
├── components/
│   ├── esp32_s3_lcd_ev_board/   # 板级支持包（BSP）
│   └── bsp_extra/               # 音频/外设扩展
├── managed_components/    # 组件管理器下载的依赖（esp-sr、lvgl、esp_lcd_touch 等）
├── spiffs/                # UI 图片、图标、音乐资源（storage 分区）
├── partitions.csv         # 分区表
├── sdkconfig.defaults     # 默认配置
└── CMakeLists.txt
```

## 环境要求

- ESP-IDF **v5.5.4**（本工程已在该版本编译通过；上游示例要求 v5.3+）
- 本机路径：IDF 工具 `C:\Espressif`，ESP-IDF 源码 `C:\esp\v5.5.4\esp-idf`
- Python 虚拟环境：`C:\Espressif\python_env\idf5.5_py3.11_env`（不要用系统 Python 3.13 执行 `export.ps1`，会找不到虚拟环境）

## 编译与烧录

在 ESP-IDF PowerShell 环境（或先执行 `C:\esp\v5.5.4\esp-idf\export.ps1`）中：

```powershell
cd C:\PNP\Case\PNP\ESP32-S3-LCD-EV-Board\Code\My_smart_panel
idf.py build
idf.py -p COM36 erase-flash    # 首次烧录建议执行，清空 NVS 让新配置生效
idf.py -p COM36 flash monitor
```

常用命令：`idf.py menuconfig`、`idf.py fullclean`、`idf.py monitor`；退出串口监视器按 `Ctrl+]`。

## 配置

- **WiFi**：修改 `main/settings.c` 中的 `DEFAULT_ESP_WIFI_SSID` / `DEFAULT_ESP_WIFI_PASS`；首次启动会写入 NVS，修改后需 `erase-flash` 才能生效
- **天气**：`idf.py menuconfig` → QWeather Configuration → `QWEATHER_REQUEST_KEY`（可在 https://console.qweather.com/#/apps 免费申请）
- **语音**：离线识别默认启用，体验完整语音交互需外接 PH-2.0 扬声器

## 注意事项

- 本板（MB v1.5 + N16R16V）**不支持 PSRAM 120M DDR(Octal)**，启用会导致上电卡死；保持默认 80M DDR 即可
- 若 esp-sr 编译报错，删除 `managed_components/espressif__esp-sr/.component_hash` 后重新编译
- 日志中出现 `i2s_common: i2s_channel_disable ...` 属正常信息，可忽略
- 480×480（SUB2）子板显示异常时，若日志等级为 Debug 需同步调高串口波特率（如 2000000）；本工程使用 800×480（SUB3），无此问题

## 参考

- 乐鑫官方用户指南：https://docs.espressif.com/projects/esp-dev-kits/zh_CN/latest/esp32s3/esp32-s3-lcd-ev-board/user_guide.html
- 上游示例：https://github.com/espressif/esp-dev-kits/tree/master/examples/esp32-s3-lcd-ev-board/examples/smart_panel
- 许可证：派生自乐鑫官方示例（Unlicense/CC0-1.0 与 Apache-2.0 混合），使用/分发时请保留相应版权声明

## 待办 / 开发计划

- [ ] 恢复音频功能并外接扬声器验证（语音识别 + 音乐播放）
- [ ] 定制 UI 页面与交互逻辑
- [ ] 接入业务后端（MQTT / HTTP API）
- [ ] 根据需求扩展设备控制（继电器、传感器等）
