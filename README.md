# Awesome DJI Goggles [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated directory of software for flying analog FPV, practicing in a simulator, sharing a live feed and working with DJI goggles recordings.

**Badge colors identify models, not support levels.** DJI FPV Goggles V2 and DJI Goggles 2 are different devices. Model names below reflect the projects’ own documentation. Check the exact firmware and air unit combination before installing a mod or updating firmware.

**Compatibility reviewed December 29, 2026.** Each project link leads to its documentation. The entries describe specific features reported by maintainers or linked reviewers. Beta, experimental and untested builds are flagged separately. An omitted model means support is unverified here. This directory has not independently tested hardware.

**Before updating for analog FPV**, check your specific mod. [The December firmware comparison](https://oscarliang.com/dji-goggles-mods/) lists Goggles 3 `01.00.1600` and N3 `01.00.0900` for several mods. It does not establish support for Goggles 3 `01.00.1700` or N3 `01.00.1500`.

## Contents

- [Mods and analog reception](#mods-and-analog-reception)
- [Simulator and desktop video in](#simulator-and-desktop-video-in)
- [Live video out and streaming](#live-video-out-and-streaming)
- [On-screen display and recordings](#on-screen-display-and-recordings)
- [Official DJI utilities](#official-dji-utilities)

## Mods and analog reception

| Project | Goggles | Description |
| --- | --- | --- |
| [Visor](https://visor.technology/) | ![Goggles 3](badges/g3.svg) · `01.00.1600` | [Paid analog receiver plugin](https://oscarliang.com/dji-goggles-3-visor-analog-review/) using the built-in radio. This entry covers analog reception only. |
| [Tinkerglass](https://tinkerglass.org/about/) · [Source](https://github.com/tinkerglass-org/tinkerglass) | ![Goggles 3](badges/g3.svg) · validated on `01.00.1600` | **Experimental** mod platform with analog reception, custom fonts and PC display. |
| [Tinkerglass for N3](https://github.com/tinkerglass-org/tinkerglass) | ![Goggles N3](badges/n3.svg) · `01.00.0900` only | **Experimental**. [Analog reception is reported](https://oscarliang.com/dji-goggles-mods/). Check each other mod separately. |
| [Shramko Analog FPV Link](https://github.com/AndriiShramko/shramko-analog-fpv-link) | ![Goggles 3](badges/g3.svg) | **Alpha** 5.8 GHz receiver. The project documents different modes for `01.00.1400` and `01.00.1600`. |
| [Shramko Analog FPV Link releases](https://github.com/AndriiShramko/shramko-analog-fpv-link/releases) | ![Goggles 2](badges/g2.svg) | **Experimental** temporary trial in v0.6.0-alpha. |
| [Shramko Analog FPV Link releases](https://github.com/AndriiShramko/shramko-analog-fpv-link/releases) | ![Goggles N3](badges/n3.svg) · `01.00.0900` | The v0.7.0-alpha package was **untested by the authors** at release. |
| [WTFOS](https://github.com/fpv-wtf/wtfos) · [Configurator](https://github.com/fpv-wtf/wtfos-configurator) | ![FPV Goggles V1](badges/v1.svg) ![FPV Goggles V2](badges/v2.svg) | Software overlay and package manager. Configurator installation requires compatible firmware. See the separate V1 and V2 requirements upstream. |

Choosing between Visor and Tinkerglass? [Joshua Bardwell’s side-by-side test](https://www.fpvknowitall.com/visor-vs-tinkerglass-dji-goggles-3/) compares analog reception, video output and Windows driver requirements.

## Simulator and desktop video in

Use the goggles as a display for a computer.

| Project | Goggles | Description |
| --- | --- | --- |
| [Shramko Goggles Link](https://github.com/AndriiShramko/shramko-goggles-link) | ![Goggles 3](badges/g3.svg) · `01.00.1300`, `01.00.1400`, `01.00.1600` | Mirrors a PC desktop or simulator over USB. Head tracking is confirmed only on Goggles 3. |
| [Shramko Goggles Link](https://github.com/AndriiShramko/shramko-goggles-link) | ![Goggles Integra](badges/integra.svg) · `01.09.00.00` | Mirrors a PC desktop or simulator over USB without head tracking. |
| [Shramko Goggles Link](https://github.com/AndriiShramko/shramko-goggles-link) | ![Goggles 2](badges/g2.svg) ![Goggles N3](badges/n3.svg) (N3 firmware `01.00.0900`) | **Beta** PC display over USB. |
| [DJI Goggles N3 PC Stream](https://github.com/ArmasF31/dji-goggles-n3-pc-stream) | ![Goggles N3](badges/n3.svg) · `01.00.09.00` | Streams a Windows desktop or simulator over USB at up to 1080p60. The author tested only the firmware shown, spelled as documented upstream. |

## Live video out and streaming

Show a spectator what the pilot sees, record on a computer or broadcast a flight.

| Project | Goggles | Description |
| --- | --- | --- |
| [DJI Goggles Bridge](https://github.com/Evols/dji-goggles-bridge) | ![Goggles 3](badges/g3.svg) | Desktop viewer, OBS or another application via a frame server. |
| [DJI Goggles Bridge for V2](https://github.com/Evols/dji-goggles-bridge) | ![FPV Goggles V2](badges/v2.svg) | Confirmed with O3 on Windows. Original Air Unit, Vista, DJI FPV drone and Avata pairings remain unverified by the maintainer. Excludes analog AV-IN and Goggles 2. |
| [FPV Studio](https://github.com/knpuma/goggle-3-liveview) | ![Goggles 3](badges/g3.svg) | macOS or Windows with multi-view, lap timing, MP4 recording and clean OBS output. |
| [YStreamer](https://github.com/YLabs-FPV/YStreamer) | ![Goggles 2](badges/g2.svg) ![Goggles Integra](badges/integra.svg) ![Goggles 3](badges/g3.svg) ![Goggles N3](badges/n3.svg) | Raspberry Pi 4B for HDMI monitors, browser viewing and network streams. Camera controls and battery/link data are available. |
| [YStreamer](https://github.com/YLabs-FPV/YStreamer) | ![FPV Goggles V1](badges/v1.svg) ![FPV Goggles V2](badges/v2.svg) | **Experimental** USB-A video only. No camera controls or battery/link data. |
| [DigiView](https://github.com/fpvout/DigiView-Android) | ![FPV Goggles V1](badges/v1.svg) ![FPV Goggles V2](badges/v2.svg) | Android phone or tablet connected over USB. |
| [voc-poc](https://github.com/fpv-wtf/voc-poc) | DJI FPV Goggles (revision unspecified) | USB video output proof of concept for developers building their own viewer. |

## On-screen display and recordings

| Project | Goggles | Description |
| --- | --- | --- |
| [MSP-OSD](https://github.com/fpv-wtf/msp-osd) | ![FPV Goggles V1](badges/v1.svg) ![FPV Goggles V2](badges/v2.svg) | Displays flight-controller telemetry using WTFOS and a compatible air unit. Can save the OSD separately alongside a recording. For V2 with O3, see the [separate O3 package](https://github.com/xNuclearSquirrel/o3-multipage-osd). |
| [HD FPV Video Tool](https://github.com/shellixyz/hd_fpv_video_tool) | File-based | Generates overlay frames from MSP-OSD `.osd` files or burns telemetry into video on Unix-like systems. No goggles connection required. |

## Official DJI utilities

| Project | Goggles | Description |
| --- | --- | --- |
| [DJI Fly](https://www.dji.com/downloads/djiapp/dji-fly) | ![Goggles 2](badges/g2.svg) ![Goggles Integra](badges/integra.svg) ![Goggles 3](badges/g3.svg) ![Goggles N3](badges/n3.svg) ![FPV Goggles V2](badges/v2.svg) (V2 with DJI Avata) | Mobile firmware updates with a compatible aircraft. Live viewing depends on the aircraft and goggles pairing. |
| [DJI Assistant 2 (Consumer Drones Series)](https://www.dji.com/downloads/softwares/dji-assistant-2-consumer-drones-series) | ![Goggles 2](badges/g2.svg) ![Goggles Integra](badges/integra.svg) ![Goggles 3](badges/g3.svg) ![Goggles N3](badges/n3.svg) ![FPV Goggles V2](badges/v2.svg) (V2 with DJI Avata) | Desktop firmware updates. Check the edition specified in your model’s manual. |

DJI firmware references cover [Goggles 3](https://dl.djicdn.com/downloads/DJI_Goggles_3/DJI_Goggles_3_User_Manual_EN.pdf#page=35), [Goggles N3](https://dl.djicdn.com/downloads/DJI_Goggles_N3/DJI_Goggles_N3_User_Manual_en.pdf#page=25), [Goggles 2](https://dl.djicdn.com/downloads/DJI_Goggles_2/User_Manual/20230428/DJI_Goggles_2_User_Manual_v1.0_en.pdf#page=44), [Goggles Integra](https://dl.djicdn.com/downloads/DJI_Goggles_Integra/20230328/DJI_Goggles_Integra_User_Manual_EN.pdf) and [FPV Goggles V2 with DJI Avata](https://dl.djicdn.com/downloads/DJI_Avata/20230328/DJI_Avata_Release_Notes_en.pdf#page=2). Follow the relevant manual for which devices to connect.

## Contributing

[Suggest a project or correction](https://github.com/yconst/awesome-dji-goggles/issues/new) or follow the [contributor guide](CONTRIBUTING.md) to submit a pull request. Please include a first-party link and the exact goggles model.

Independent community directory, unaffiliated with DJI. The [CC0 dedication](LICENSE) covers this list. Each linked project has its own license and pricing.
