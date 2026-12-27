<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/readme-brand-dark.png">
  <img src="docs/images/readme-brand-light.png" alt="HomeTiles" height="73">
</picture>

Touch dashboards for Home Assistant on ESP32 displays.<br>
Lights, climate, sensors, energy, weather, cameras and more on a 4 to 10.1 inch touch screen.

<a href="https://galusperes.github.io/"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/readme-nav-demo.png"><img src="docs/images/readme-nav-demo-light.png" alt="Live demo" height="42"></picture></a>
<a href="https://galusperes.github.io/first-dashboard/"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/readme-nav-docs.png"><img src="docs/images/readme-nav-docs-light.png" alt="Documentation" height="42"></picture></a>
<a href="https://galusperes.github.io/#flash"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/readme-nav-flasher.png"><img src="docs/images/readme-nav-flasher-light.png" alt="Online flasher" height="42"></picture></a>
<a href="https://github.com/GalusPeres/HomeTiles/releases/latest"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/readme-nav-firmware-v0912.png"><img src="docs/images/readme-nav-firmware-v0912-light.png" alt="Firmware v0.9.12" height="42"></picture></a>
<a href="https://github.com/GalusPeres/HomeTiles-Bridge"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/readme-nav-bridge-v0912.png"><img src="docs/images/readme-nav-bridge-v0912-light.png" alt="HomeTiles Bridge v0.9.12" height="42"></picture></a>
<a href="https://buymeacoffee.com/galusperes"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/readme-nav-coffee.png"><img src="docs/images/readme-nav-coffee-light.png" alt="Buy Me a Coffee" height="42"></picture></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/readme-hero-v0912-dark.png">
  <img src="docs/images/readme-hero-v0912-light.png" alt="The Home page on a 10.1 inch panel: lights, weather, music, power flow, blinds, a timer and sensors" width="100%">
</picture>

</div>

---

## 中文版说明（简体中文本地化）

> 本仓库是 [**GalusPeres/HomeTiles**](https://github.com/GalusPeres/HomeTiles) 的**简体中文本地化版本**，基于上游 **v0.9.12**，严格遵循原项目 [MIT License](LICENSE)。
>
> 感谢原作者 **Sebastian Galus Peres（[@GalusPeres](https://github.com/GalusPeres)）** 的开源工作 🙏 —— 本仓库仅在上游基础上做中文化修改，所有核心功能与设计均来自原项目。

### 与上游的差异（仅中文本地化相关）

- **完整简体中文界面**：新增 zh-CN 语言包，菜单、设置页、提示、状态全部翻译为中文
- **内置中文字体库**：Noto Sans SC 点阵字体，12 / 14 / 16 / 20 / 24 / 28 / 32 七档字号，约 1000 个常用汉字，覆盖界面文本与 Home Assistant 设备名
- **语音条样式微调**：悬浮式流光玻璃条（跑马灯效果），点按可返回原页面
- **中文显示修复**：修复 Home Assistant 下发文本中 `\uXXXX` 转义未解码导致的乱码（如空调风速模式）
- **麦克风增益默认值调高**（42 dB），唤醒词识别更灵敏

### 编译与刷入

```bash
# 依赖：arduino-cli + esp32 核心 4.0
arduino-cli compile --fqbn "esp32:esp32:esp32p4:FlashSize=32M,PartitionScheme=app13M_data7M_32MB,PSRAM=enabled,ChipVariant=postv3" \
  --build-property "compiler.cpp.extra_flags=-DLV_CONF_INCLUDE_SIMPLE -I<src目录>" \
  --build-property "compiler.libraries.ldflags=-L<esp-tflite-micro路径>/lib/esp32p4 -lhometiles_tflm" \
  <src目录>

# 刷入（ESP32-P4，32MB Flash）
python3 -m esptool --chip esp32p4 write_flash 0x8000 partitions.bin 0x10000 HomeTiles.ino.bin
```

也可直接下载 [Releases](../../releases) 里的编译产物。

### 免责声明

- 本仓库为个人使用的小型本地化修改，**非官方发布**；原版功能、更新与文档请认准[上游仓库](https://github.com/GalusPeres/HomeTiles)
- 如遇与原版相关的问题，请优先到上游反馈
- 本仓库与原作者无隶属关系；如有任何问题可联系原作者或开 Issue 说明

---


## Features

- **Runs on the panel itself.** The firmware draws the dashboard, no tablet and no browser on the wall.
- **Set up in your browser.** Place the tiles in the Web Admin and see them the way the panel shows them. No YAML.
- **Direct link to Home Assistant.** Encrypted and in your own network, without a cloud or an MQTT broker.
- **24 tile types,** from switches, climate and media to power flow, cameras, locks and a robot vacuum. [See all tiles](https://galusperes.github.io/tiles/)
- **Dark and light theme, landscape and upright, nine languages,** and updates over WiFi.

No panel yet? Try the [live demo](https://galusperes.github.io/) in your browser.

## Supported panels

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/readme-sizes-dark.png">
  <img src="docs/images/readme-sizes-light.png" alt="The same dashboard on panels with 10.1, 8, 7, 5, 4.3 and 4 inches, to scale" width="100%">
</picture>

| Size | Panels |
| --- | --- |
| **10.1&nbsp;inch** | **Guition JC8012P4A1** · Waveshare LCD-10.1 (P4) · Elecrow CrowPanel Advanced 10.1 |
| **8&nbsp;inch** | **Waveshare LCD-8 (P4)** |
| **7&nbsp;inch** | Guition JC1060P470C · Waveshare LCD-7B (P4 and S3) · Guition JC1060F570C\* · Waveshare LCD-7 (P4 and S3)\* |
| **5&nbsp;inch** | **M5Stack Tab5** · BIGTREETECH Panda Touch · Waveshare LCD-5 (P4) |
| **4.3&nbsp;inch** | Guition JC4880P443 · Waveshare LCD-4.3 (P4) |
| **4&nbsp;inch** | **Waveshare LCD-4B (P4)** · Waveshare LCD-4B (S3) · Waveshare LCD-4 (S3) · Waveshare 86 Panel ETH-2RO · **Guition ESP32-4848S040** · Golden Security GS-T3E · Panlee ZX3D95CE01S |

**Bold:** the maintainer's own panels, every version is tested on them completely.<br>
\* New, not or only partly confirmed on a real panel yet. Some panels come in several revisions with their own firmware: see the [full list](https://galusperes.github.io/panels/) and [which one to buy](https://galusperes.github.io/panels/#which-one).

## Get started

1. **[Flash the panel](https://galusperes.github.io/#flash)** in Chrome or Edge with a USB cable.
2. **Install [HomeTiles Bridge](https://github.com/GalusPeres/HomeTiles-Bridge)** in Home Assistant through the Marketplace (HACS before Home Assistant 2026.11):

   [![Open your Home Assistant instance and open the HomeTiles Bridge repository in the Marketplace.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=GalusPeres&repository=HomeTiles-Bridge&category=integration)

3. **Pair the panel:** Home Assistant finds it, and both show the same number.
4. **Add your tiles** in the Web Admin: [your first dashboard](https://galusperes.github.io/first-dashboard/)

## Screenshots

### Pages

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/readme-pages-v0912-dark.png">
  <img src="docs/images/readme-pages-v0912-light.png" alt="Four pages: lights by room, climate and blinds, energy with power flow and graphs, and the house with lock, alarm, vacuum and a camera" width="100%">
</picture>

### Popups

<img src="docs/images/readme-popups-v099.png" alt="Popups for a light, climate, weather, the media player and its speakers, sensor history in the light theme, the rain radar, a webcam and a robot vacuum" width="100%">

### Web Admin

<img src="docs/images/readme-webadmin-v0912.webp" alt="Web Admin with the live preview of the Home page and the settings of the selected tile" width="100%">

## New in v0.9.12

- **Live video on tiles:** a Camera tile can play its camera right on the page.
- **Faster on every panel:** pages, popups, sliders and camera pictures.
- **Swipe animation:** the page follows your finger, if you switch it on.
- **Night mode:** dimmer or off between two times.
- **Buttons, rotary encoders, DHT sensors and LED strips** on panels with free pins.
- **Import** also fits a dashboard to a smaller panel.
- **[HomeTiles for Windows](https://galusperes.github.io/windows/):** no panel yet? Run it on your PC (preview).

[All changes](https://github.com/GalusPeres/HomeTiles/releases) · [Coming from v0.8.0 or older](https://galusperes.github.io/advanced-setup/#from-mqtt)

## Help

[Firmware updates](https://galusperes.github.io/updating/) · [Troubleshooting](https://galusperes.github.io/faq/) · [Report a problem](https://github.com/GalusPeres/HomeTiles/issues) · [Contribute](CONTRIBUTING.md) · [Architecture](ARCHITECTURE.md)

HomeTiles is free and open source under the [MIT License](LICENSE).
