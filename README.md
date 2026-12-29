# Awesome DJI Goggles [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated directory of software for flying analog FPV, practicing in a simulator, sharing a live feed and working with DJI goggles recordings.

**Check the model name first.** DJI FPV Goggles V2 and DJI Goggles 2 are different devices. Model names below reflect the projects’ own documentation. Check the exact firmware and air unit combination before installing a mod or updating firmware.

## Contents

- [Mods and analog reception](#mods-and-analog-reception)
- [Simulator and desktop video in](#simulator-and-desktop-video-in)
- [Live video out and streaming](#live-video-out-and-streaming)
- [On-screen display and recordings](#on-screen-display-and-recordings)
- [Official DJI utilities](#official-dji-utilities)

## Mods and analog reception

| Project | Goggles | What it adds |
| --- | --- | --- |
| [Visor](https://visor.technology/) | Goggles 3 | Plugin marketplace with a paid analog receiver plugin that uses the goggles’ built-in radio. |
| [Tinkerglass](https://tinkerglass.org/about/) · [Source](https://github.com/tinkerglass-org/tinkerglass) | Goggles 3 | Open-source platform for installing individual mods, including analog reception, custom fonts and PC display. |
| [Shramko Analog FPV Link](https://github.com/AndriiShramko/shramko-analog-fpv-link) | Goggles 3 | Experimental 5.8 GHz analog receiver for Shramko Goggles Link. The project labels it **alpha**. |
| [WTFOS](https://github.com/fpv-wtf/wtfos) · [Configurator](https://github.com/fpv-wtf/wtfos-configurator) | FPV Goggles V1 and V2 | Software overlay and browser-based package manager for extensions such as MSP-OSD. |

Choosing between Visor and Tinkerglass? [Joshua Bardwell’s side-by-side test](https://www.fpvknowitall.com/visor-vs-tinkerglass-dji-goggles-3/) compares analog reception, video output and Windows driver requirements.

## Simulator and desktop video in

Use the goggles as a display for a computer.

- [Shramko Goggles Link](https://github.com/AndriiShramko/shramko-goggles-link) — Sends a PC desktop or FPV simulator over USB to Goggles 3 or Integra. Supports head tracking on Goggles 3.
- [DJI Goggles N3 PC Stream](https://github.com/ArmasF31/dji-goggles-n3-pc-stream) — Streams a Windows desktop or simulator to Goggles N3 over USB at up to 1080p60.

## Live video out and streaming

Show a spectator what the pilot sees, record on a computer or broadcast a flight.

| Project | Goggles | Destination |
| --- | --- | --- |
| [DJI Goggles Bridge](https://github.com/Evols/dji-goggles-bridge) | Goggles 3 and FPV Goggles V2 | Desktop viewer, OBS or another application via a frame server. |
| [FPV Studio](https://github.com/knpuma/goggle-3-liveview) | Goggles 3 | macOS or Windows with multi-view, lap timing, MP4 recording and clean OBS output. |
| [YStreamer](https://github.com/YLabs-FPV/YStreamer) | Goggles 2, Integra, Goggles 3 and N3 | Raspberry Pi 4B for HDMI monitors, browser viewing and network streams. V1 and V2 support is experimental. |
| [DigiView](https://github.com/fpvout/DigiView-Android) | DJI FPV Goggles | Android phone or tablet connected over USB. |
| [voc-poc](https://github.com/fpv-wtf/voc-poc) | DJI FPV Goggles | USB video output proof of concept for developers building their own viewer. |

## On-screen display and recordings

- [MSP-OSD](https://github.com/fpv-wtf/msp-osd) — Displays flight-controller telemetry in the goggles using WTFOS. Can save the on-screen display (OSD) separately alongside a flight recording.
- [HD FPV Video Tool](https://github.com/shellixyz/hd_fpv_video_tool) — Generates overlay frames from compatible `.osd` files or burns telemetry into recorded video from the command line on Unix-like systems.

## Official DJI utilities

- [DJI Fly](https://www.dji.com/downloads/djiapp/dji-fly) — Mobile app for activation, updates and live viewing with compatible goggles and aircraft.
- [DJI Assistant 2 (Consumer Drones Series)](https://www.dji.com/downloads/softwares/dji-assistant-2-consumer-drones-series) — Desktop firmware utility for supported models, including Goggles 3. Check DJI’s supported products list for the correct edition.

## Contributing

[Suggest a project or correction](https://github.com/yconst/awesome-dji-goggles/issues/new) or [send a pull request](CONTRIBUTING.md). Please include a first-party link and the exact goggles model.

Independent community directory, unaffiliated with DJI. The [CC0 dedication](LICENSE) covers this list. Each linked project has its own license and pricing.
