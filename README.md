# Awesome DJI Goggles [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

Fly an analog tiny whoop with your DJI goggles, or explore experimental HDZero reception on Goggles 3. Find the receivers, plugins and tools that work with your headset.

## Contents

- [Analog and digital reception](#analog-and-digital-reception)
- [Simulator and desktop video in](#simulator-and-desktop-video-in)
- [Live video out and streaming](#live-video-out-and-streaming)
- [On-screen display and recordings](#on-screen-display-and-recordings)
- [Official DJI utilities](#official-dji-utilities)
- [Visor plugins](#visor-plugins)
- [Tinkerglass plugins](#tinkerglass-plugins)
- [WTFOS packages](#wtfos-packages)
- [Head tracking and controllers](#head-tracking-and-controllers)
- [Developer tools and research](#developer-tools-and-research)
- [Archived and legacy projects](#archived-and-legacy-projects)

## Analog and digital reception

| Project | Goggles | Description |
| --- | --- | --- |
| [Visor](https://visor.technology/) | ![Goggles 3](badges/g3.svg) · `01.00.1600` | [Paid analog receiver plugin](https://oscarliang.com/dji-goggles-3-visor-analog-review/) using the built-in radio. This entry covers analog reception only. |
| [OpenOFDM (HDZero)](https://github.com/OpenOFDM/openofdm) | ![Goggles 3](badges/g3.svg) | **Experimental**. Receive HDZero-compatible digital video through the built-in radio with Tinkerglass. Receive only. |
| [Tinkerglass](https://tinkerglass.org/about/) · [Source](https://github.com/tinkerglass-org/tinkerglass) | ![Goggles 3](badges/g3.svg) · validated on `01.00.1600` | **Experimental** mod platform with analog reception, custom fonts and PC display. |
| [Tinkerglass for N3](https://github.com/tinkerglass-org/tinkerglass) | ![Goggles N3](badges/n3.svg) · `01.00.0900` only | **Experimental**. [Analog reception is reported](https://oscarliang.com/dji-goggles-mods/). Check each other mod separately. |
| [Raven](https://github.com/raven-analog/raven) | ![Goggles 3](badges/g3.svg) · `01.00.1600` | **Beta**. Combines four antennas for analog reception with picture controls and DVR. [N3 work is paused](https://oscarliang.com/dji-goggles-mods/). |
| [OpenN3Display](https://github.com/nitinbngowda/OpenN3Display) | ![Goggles N3](badges/n3.svg) · `01.00.0900` | **Experimental**. Receive and record analog video or display a Windows simulator over USB. |
| [HaloOS](https://halo.racecopter.io/) | ![Goggles 2](badges/g2.svg) | **Beta**. Native analog reception in [public beta](https://oscarliang.com/dji-goggles-mods/). [HDMI input](https://halo.racecopter.io/hdmi-in.html) requires a USB capture card. |
| [HaloOS](https://halo.racecopter.io/analog.html) | ![Goggles Integra](badges/integra.svg) | **Experimental**. [Limited test access](https://oscarliang.com/dji-goggles-mods/) for native analog and DVR. Wi-Fi and Bluetooth features differ from Goggles 2. |
| [fpvOS for Tinkerglass](https://github.com/bkleiner/tinkerglass-mod-fpvos) | ![Goggles 3](badges/g3.svg) · `01.00.1600` | **Alpha**. Digital Open8030 link tested with one BETAFPV P1 AIO. The author reports short flights only. |
| [fpvOS for Tinkerglass](https://github.com/bkleiner/tinkerglass-mod-fpvos) | ![Goggles N3](badges/n3.svg) · `01.00.0900` | **Experimental**. **Untested** on N3 hardware according to the developer. |
| [OpenGoggles](https://github.com/morrob955/OpenGoggles) | ![Goggles 3](badges/g3.svg) | **Experimental**. Adds analog reception and custom menus. Persistent installation changes a system file. |
| [Internal analog SDR](https://github.com/neonlightzz/goggles-v2-analog-sdr) | ![FPV Goggles V2](badges/v2.svg) | **Proof of concept**. Demonstrates live analog color video. [Tests showed incomplete frames](https://oscarliang.com/dji-goggles-mods/). |
| [Goggles 2 Android Bridge](https://github.com/devilcg/goggles2-android-bridge) | ![Goggles 2](badges/g2.svg) | Use an Android phone to feed camera or external USB receiver video into stock goggles. |
| [Shramko Analog FPV Link](https://github.com/AndriiShramko/shramko-analog-fpv-link) | ![Goggles 3](badges/g3.svg) | **Alpha** 5.8 GHz receiver. The project documents different modes for `01.00.1400` and `01.00.1600`. |
| [Shramko Analog FPV Link releases](https://github.com/AndriiShramko/shramko-analog-fpv-link/releases) | ![Goggles 2](badges/g2.svg) | **Experimental** temporary trial in v0.6.0-alpha. |
| [Shramko Analog FPV Link releases](https://github.com/AndriiShramko/shramko-analog-fpv-link/releases) | ![Goggles N3](badges/n3.svg) · `01.00.0900` | The v0.7.0-alpha package was **untested by the authors** at release. |
| [OpenG3](https://github.com/LeZed97/OpenG3) | ![Goggles 3](badges/g3.svg) | **Experimental**. Customize menus, themes and overlays. The developer tested with an Avata 2. |
| [WTFOS](https://github.com/fpv-wtf/wtfos) · [Configurator](https://github.com/fpv-wtf/wtfos-configurator) | ![FPV Goggles V1](badges/v1.svg) ![FPV Goggles V2](badges/v2.svg) | Software overlay and package manager. Configurator installation requires compatible firmware. See the separate V1 and V2 requirements upstream. |

> [!NOTE]
> Badge colors identify models. DJI FPV Goggles V2 and DJI Goggles 2 are different devices. Check the exact firmware and air unit combination before installing a mod or updating firmware.

**Compatibility reviewed December 29, 2026.** Each project link leads to its documentation. The entries describe specific features reported by maintainers or linked reviewers. Beta, experimental and untested builds are flagged separately. An omitted model means support is unverified here. This directory has not independently tested hardware.

**Before updating for analog FPV**, check your specific mod. [The December firmware comparison](https://oscarliang.com/dji-goggles-mods/) lists Goggles 3 `01.00.1600` and N3 `01.00.0900` for several mods. It does not establish support for Goggles 3 `01.00.1700` or N3 `01.00.1500`.

Choosing between Visor and Tinkerglass? [Joshua Bardwell’s side-by-side test](https://www.fpvknowitall.com/visor-vs-tinkerglass-dji-goggles-3/) compares analog reception, video output and Windows driver requirements.

## Simulator and desktop video in

Use the goggles as a display for a computer.

| Project | Goggles | Description |
| --- | --- | --- |
| [Shramko Goggles Link](https://github.com/AndriiShramko/shramko-goggles-link) | ![Goggles 3](badges/g3.svg) · `01.00.1300`, `01.00.1400`, `01.00.1600` | Mirrors a PC desktop or simulator over USB. Head tracking is confirmed only on Goggles 3. |
| [Shramko Goggles Link](https://github.com/AndriiShramko/shramko-goggles-link) | ![Goggles Integra](badges/integra.svg) · `01.09.00.00` | Mirrors a PC desktop or simulator over USB without head tracking. |
| [Shramko Goggles Link](https://github.com/AndriiShramko/shramko-goggles-link) | ![Goggles 2](badges/g2.svg) ![Goggles N3](badges/n3.svg) (N3 firmware `01.00.0900`) | **Beta** PC display over USB. |
| [DJI Goggles N3 PC Stream](https://github.com/ArmasF31/dji-goggles-n3-pc-stream) | ![Goggles N3](badges/n3.svg) · `01.00.09.00` | Streams a Windows desktop or simulator over USB at up to 1080p60. The author tested only the firmware shown, spelled as documented upstream. |
| [Goggles Bridge](https://github.com/Ammaar-Alam/goggles-bridge) | ![Goggles 2](badges/g2.svg) | Windows or Mac to stock firmware over USB in Virtual Flight mode. Tested on `01.11.00.00`, `01.12.00.00` and `01.14.00.00`. |
| [Goggles Bridge](https://github.com/Ammaar-Alam/goggles-bridge) | ![Goggles Integra](badges/integra.svg) | Windows or Mac to stock firmware over USB. Tested on `01.09.00.00`. |
| [Goggles Cast](https://github.com/baldden/goggles-cast) | ![Goggles 2](badges/g2.svg) ![Goggles Integra](badges/integra.svg) | Mirror a Windows desktop over USB. |
| [GoggleCast](https://github.com/beaver-fpv/GoggleCast) | ![Goggles 3](badges/g3.svg) | Send Windows video and audio over DLNA. Goggles 2 compatibility remains untested. |
| [DJI Moonlight](https://github.com/fpv-wtf/dji-moonlight-shim) | FPV Goggles · revision unspecified | Stream PC games over USB through WTFOS. |
| [StickTime](https://github.com/guerradr/tinkerglass-mod-sticktime) | ![Goggles 3](badges/g3.svg) | **Beta**. Practice in a simulator running directly on the goggles with Tinkerglass. Development preview. |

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
| [IM-LINK](https://github.com/IMFPV/IM-LINK) | ![Goggles 3](badges/g3.svg) | View, replay and record on Windows, macOS or Linux over Wi-Fi or USB. Includes OBS integration. |
| [IM-TAP](https://github.com/IMFPV/IM-TAP) | ![Goggles 3](badges/g3.svg) | **Experimental**. Send native O4 video to IM-LINK. Tested on `01.00.16.00` as written upstream. |
| [IM-TAP](https://github.com/IMFPV/IM-TAP) | ![Goggles Integra](badges/integra.svg) | **Experimental**. Send native video from an O4 Air Unit to IM-LINK. Requires a separate Integra setup. |
| [SquirrelReceiver](https://github.com/xNuclearSquirrel/SquirrelReceiver) | ![Goggles 3](badges/g3.svg) | Receive Wi-Fi live view on Windows. Wired USB reception requires Pro. |
| [Third Eye](https://github.com/wllm-rbnt/third-eye) | ![Goggles 3](badges/g3.svg) | Receive the H.264 feed over USB on Linux. |
| [Cosmostreamer (paid)](https://cosmostreamer.com/products/djigoggles2/) | ![Goggles 2](badges/g2.svg) ![Goggles Integra](badges/integra.svg) ![Goggles 3](badges/g3.svg) ![Goggles N3](badges/n3.svg) | Send video to a display or network stream using dedicated hardware or a supported Raspberry Pi. |
| [Cosmostreamer (paid)](https://cosmostreamer.com/products/djigoggles2/) | ![FPV Goggles V1](badges/v1.svg) ![FPV Goggles V2](badges/v2.svg) | Receive video without remote camera adjustments. |
| [TW Streamer Hub](https://apps.apple.com/us/app/tw-streamer/id6810510548) | ![Goggles 3](badges/g3.svg) ![FPV Goggles V1](badges/v1.svg) ![FPV Goggles V2](badges/v2.svg) | Relay USB video from a Mac to OBS, VLC or a broadcast network. |
| [DigiView SBC](https://github.com/fpvout/DigiView-SBC) | ![FPV Goggles V1](badges/v1.svg) ![FPV Goggles V2](badges/v2.svg) | Display USB video through a Raspberry Pi. |
| [VOC Web](https://github.com/fpv-wtf/voc-web) | FPV Goggles · revision unspecified | Browser-based video output project. |
| [Screen Cast Viewer](https://github.com/szkocot/tinkerglass-screencast-viewer) | ![Goggles 3](badges/g3.svg) | Watch Tinkerglass Screen Cast on Apple silicon or through a browser and local bridge. |
| [Phone Cast](https://github.com/BoxThatBeat/tinkerglass-phone-cast) | ![Goggles 3](badges/g3.svg) | **Proof of concept**. Relay Tinkerglass Screen Cast through a computer to a phone browser. |

## On-screen display and recordings

| Project | Goggles | Description |
| --- | --- | --- |
| [MSP-OSD](https://github.com/fpv-wtf/msp-osd) | ![FPV Goggles V1](badges/v1.svg) ![FPV Goggles V2](badges/v2.svg) | Displays flight-controller telemetry using WTFOS and a compatible air unit. Can save the OSD separately alongside a recording. For V2 with O3, see the [separate O3 package](https://github.com/xNuclearSquirrel/o3-multipage-osd). |
| [HD FPV Video Tool](https://github.com/shellixyz/hd_fpv_video_tool) | File-based | Generates overlay frames from MSP-OSD `.osd` files or burns telemetry into video on Unix-like systems. No goggles connection required. |
| [O3 Overlay Tool](https://github.com/xNuclearSquirrel/O3_OverlayTool) | File-based | Render O3 `.osd` data onto video. The author recommends the air unit recording for best results. |
| [WTFOsd](https://gitlab.com/timod/WTFOsd) | File-based | Work with recorded WTFOS telemetry overlays. |

## Official DJI utilities

| Project | Goggles | Description |
| --- | --- | --- |
| [DJI Fly](https://www.dji.com/downloads/djiapp/dji-fly) | ![Goggles 2](badges/g2.svg) ![Goggles Integra](badges/integra.svg) ![Goggles 3](badges/g3.svg) ![Goggles N3](badges/n3.svg) ![FPV Goggles V2](badges/v2.svg) (V2 with DJI Avata) | Mobile firmware updates with a compatible aircraft. Live viewing depends on the aircraft and goggles pairing. |
| [DJI Assistant 2 (Consumer Drones Series)](https://www.dji.com/downloads/softwares/dji-assistant-2-consumer-drones-series) | ![Goggles 2](badges/g2.svg) ![Goggles Integra](badges/integra.svg) ![Goggles 3](badges/g3.svg) ![Goggles N3](badges/n3.svg) ![FPV Goggles V2](badges/v2.svg) (V2 with DJI Avata) | Desktop firmware updates. Check the edition specified in your model’s manual. |

DJI firmware references cover [Goggles 3](https://dl.djicdn.com/downloads/DJI_Goggles_3/DJI_Goggles_3_User_Manual_EN.pdf#page=35), [Goggles N3](https://dl.djicdn.com/downloads/DJI_Goggles_N3/DJI_Goggles_N3_User_Manual_en.pdf#page=25), [Goggles 2](https://dl.djicdn.com/downloads/DJI_Goggles_2/User_Manual/20230428/DJI_Goggles_2_User_Manual_v1.0_en.pdf#page=44), [Goggles Integra](https://dl.djicdn.com/downloads/DJI_Goggles_Integra/20230328/DJI_Goggles_Integra_User_Manual_EN.pdf) and [FPV Goggles V2 with DJI Avata](https://dl.djicdn.com/downloads/DJI_Avata/20230328/DJI_Avata_Release_Notes_en.pdf#page=2). Follow the relevant manual for which devices to connect.

## Visor plugins

[Plugin guide](https://derafpv.com/blog/dji-goggles-3-visor-mod-custom-osd-video-out/) · Check the marketplace for prices and availability.

| Project | Goggles | Description |
| --- | --- | --- |
| [Core tweaks](https://visor.technology/) | ![Goggles 3](badges/g3.svg) | Change themes and menu sounds. Bundled with plugin purchases. |
| [Font Engine](https://visor.technology/) | ![Goggles 3](badges/g3.svg) | Load custom fonts for flight-controller telemetry. |
| [Sim Display](https://visor.technology/) | ![Goggles 3](badges/g3.svg) | Send a PC simulator window to the goggles. |
| [Camera PiP](https://visor.technology/) | ![Goggles 3](badges/g3.svg) | Keep a small Real View camera feed beside the flight view. |
| [Analog VRX](https://visor.technology/) | ![Goggles 3](badges/g3.svg) | **Beta**. Receive analog video, scan channels and record to DVR. See the [flight test](https://oscarliang.com/dji-goggles-3-visor-analog-review/). |
| [Native Video Output](https://visor.technology/) | ![Goggles 3](badges/g3.svg) | Send the encoded video feed to a computer. |
| [Mobile Bitrate](https://visor.technology/) | ![Goggles 3](badges/g3.svg) | **Announced** in the overview. Check availability before purchase. |

## Tinkerglass plugins

[Official catalog](https://tinkerglass.org/mods/) · [Development builds](https://dev.tinkerglass.org/) · [Community review queue](https://github.com/tinkerglass-org/tinkerglass-mods/issues). Community submissions may still be under review.

| Project | Goggles | Description |
| --- | --- | --- |
| [Aircraft List](https://github.com/tinkerglass-org/tinkerglass-mod-aircraft-list) | ![Goggles 3](badges/g3.svg) ![Goggles N3](badges/n3.svg) | Hide unused aircraft from the selection menu. |
| [Background](https://github.com/tinkerglass-org/tinkerglass-mod-background) | ![Goggles 3](badges/g3.svg) ![Goggles N3](badges/n3.svg) | Choose a home screen background or upload an image. |
| [Themes](https://github.com/tinkerglass-org/tinkerglass-mod-themes) | ![Goggles 3](badges/g3.svg) ![Goggles N3](badges/n3.svg) | Match menu and console colors. |
| [Sounds](https://github.com/tinkerglass-org/tinkerglass-mod-sounds) | ![Goggles 3](badges/g3.svg) | Replace button clicks with quieter sounds or chimes. |
| [OSD Fonts](https://github.com/tinkerglass-org/tinkerglass-mod-osd-fonts) | ![Goggles 3](badges/g3.svg) | Choose fonts for goggles readouts and Betaflight or INAV overlays. |
| [Quality of Life](https://github.com/tinkerglass-org/tinkerglass-mod-qol) | ![Goggles 3](badges/g3.svg) | Toggle individual menu and display preferences. |
| [Real View Wide](https://github.com/tinkerglass-org/tinkerglass-mod-realview-wide) | ![Goggles 3](badges/g3.svg) | Widen the view from the outward-facing camera. |
| [Analog FPV](https://github.com/tinkerglass-org/tinkerglass-mod-analog) | ![Goggles 3](badges/g3.svg) | **Stable**. The plugin README calls `01.00.1600` build 38460 stable. The [web catalog](https://tinkerglass.org/mods/) still labels it beta. |
| [Analog FPV](https://github.com/tinkerglass-org/tinkerglass-mod-analog) | ![Goggles N3](badges/n3.svg) | **Experimental**. The [development build](https://oscarliang.com/dji-goggles-mods/) covers `01.00.0900`. The public catalog still describes the G3 version. |
| [Network](https://github.com/tinkerglass-org/tinkerglass-mod-network) | ![Goggles 3](badges/g3.svg) | **Beta**. Join Wi-Fi or create a hotspot. See [platform differences](https://github.com/tinkerglass-org/tinkerglass/blob/main/docs/platforms.md) before choosing network mods. |
| [PC Display](https://github.com/tinkerglass-org/tinkerglass-mod-pcdisplay) | ![Goggles 3](badges/g3.svg) | Mirror a computer over USB with head tracking. |
| [PC Sim N3](https://github.com/vsserafim/tinkerglass-mod-pcsim-n3) | ![Goggles N3](badges/n3.svg) | **Experimental**. Display a PC simulator over USB on `01.00.0900`. No sound or head tracking. |
| [Screen Cast](https://github.com/tinkerglass-org/tinkerglass-mod-screencast) | ![Goggles 3](badges/g3.svg) | **Beta**. Forward the aircraft view to a PC over USB or a network. |
| [Raw Stream](https://github.com/felizey/tinkerglass-mod-raw-stream) | ![Goggles 3](badges/g3.svg) | **Experimental**. Stream video from the goggles to a computer. |
| [HUD](https://github.com/evan-zubov/tinkerglass-mod-hud) | ![Goggles 3](badges/g3.svg) | **Beta**. Overlay attitude, heading, speed and altitude. |
| [LUT](https://github.com/skermiebroTech/tinkerglass-mod-lut) | ![Goggles 3](badges/g3.svg) | **Experimental**. Preview color grading on the live image. |
| [Defogger](https://github.com/capyplivl/tinkerglass-mod-defogger) | ![Goggles 3](badges/g3.svg) | Automatically engage the high-speed fan for lens defogging. |
| [Bluetooth Headphones](https://github.com/Kristian-Buriasco/tinkerglass-mod-headphones) | ![Goggles 3](badges/g3.svg) | **Alpha**. Listen to album playback and system sounds through Bluetooth headphones. |
| [Thermal Camera](https://github.com/zoladkow/tinkerglass-mod-thermalcam) | ![Goggles N3](badges/n3.svg) | **Beta**. View a connected Topdon TM033 USB-C thermal camera. Tested on `01.00.0900`. |
| [GoggleCam](https://github.com/LAP87/tinkerglass-mod-gogglecam) | ![Goggles N3](badges/n3.svg) | Logitech C920 webcam viewer. Author reports `01.00.1300`, outside the platform’s published N3 target. Verify before use. |
| [FlightDeck](https://github.com/kalabayevaltair/tinkerglass-mod-flightdeck) | ![Goggles 3](badges/g3.svg) | Display a health bar and a preflight checklist. |
| [BFConfig](https://github.com/kalabayevaltair/tinkerglass-mod-bfconfig) | ![Goggles 3](badges/g3.svg) | **Alpha**. Betaflight configuration interface. Tested with a mock controller only, pending a live USB test. |
| [Model Finder](https://github.com/gerdluthe/tinkerglass-mod-model-finder) | ![Goggles 3](badges/g3.svg) | **Alpha**. Turn the last GPS position into a phone-readable QR code. **Untested** on physical goggles. |
| [RF Scope](https://github.com/Riebart/tinkerglass-mod-rfscope) | Tinkerglass · revision unspecified | **Experimental**. Spectrum viewer proposal. The README still contains template text. Hardware support is unverified. |
| [Doom](https://github.com/tinkerglass-org/tinkerglass-mod-doom) | ![Goggles 3](badges/g3.svg) | Play on the headset using head movement to aim. The developer distinguishes tested builds from experimental controls. |

## WTFOS packages

[Package registry](https://github.com/fpv-wtf/opkg-repo) for the original DJI FPV family.

| Project | Goggles | Description |
| --- | --- | --- |
| [O3 Multipage OSD](https://github.com/xNuclearSquirrel/o3-multipage-osd) | ![FPV Goggles V2](badges/v2.svg) | Use multiple telemetry pages with an O3 Air Unit. |
| [Battery Config](https://github.com/btastic/goggles-battery-config) | ![FPV Goggles V1](badges/v1.svg) ![FPV Goggles V2](badges/v2.svg) | Adjust the low-battery warning thresholds. |
| [Live Audio](https://github.com/shambler123/wtf_dji_fpv_live_audio) | ![FPV Goggles V1](badges/v1.svg) | Listen to the original Air Unit microphone. Excludes Vista and Runcam Link. |
| [AV-IN Mods](https://github.com/d3vl/wtfos-avin-mods) | FPV Goggles · revision unspecified | Choose the video standard and behavior on signal loss. |
| [AV-IN Startup](https://github.com/emulamer/avin-startup) | FPV Goggles · revision unspecified | Start in analog input mode. |
| [Auto Record](https://github.com/loudnl/wtfos-auto-record) | FPV Goggles · revision unspecified | Start recording automatically. |
| [Image Changer](https://github.com/d3vl/wtfos-image-changer) | FPV Goggles · revision unspecified | Replace splash and screensaver images. |
| [Image Configurator](https://github.com/d3vl/wtfos-image-configurator) | FPV Goggles · revision unspecified | Configure custom imagery. |
| [WTFOS Tweaks](https://github.com/fpv-wtf/wtfos-tweaks) | FPV Goggles · revision unspecified | System preferences and binding fixes. |
| [Modloader](https://github.com/fpv-wtf/wtfos-modloader) | ![FPV Goggles V1](badges/v1.svg) ![FPV Goggles V2](badges/v2.svg) | Load extensions into supported goggles applications. |
| [Doom for DJI](https://github.com/fpv-wtf/dfbdoom) | ![FPV Goggles V2](badges/v2.svg) | **Experimental**. On-device game port. The author reports testing on V2 only. |

## Head tracking and controllers

| Project | Goggles | Description |
| --- | --- | --- |
| [Eyepiece PC](https://github.com/tinkerglass-org/eyepiece-pc) | ![Goggles 3](badges/g3.svg) | Send a PC display over USB and receive head tracking from the goggles. |
| [ELRS Joy](https://github.com/guerradr/tinkerglass-mod-elrs_joy) | ![Goggles 3](badges/g3.svg) | **Beta**. Use an ExpressLRS Wi-Fi joystick with compatible mods. |
| [ELRS Backpack](https://github.com/FLORIANSV35/tinkerglass-mod-backpack) | Tinkerglass · Wi-Fi required | **Beta**. Follow radio channel changes and the DVR switch over Wi-Fi. |
| [RC Bridge](https://github.com/Jm9798/tinkerglass-mod-rc_bridge) | ![Goggles 3](badges/g3.svg) | **Alpha**. **Hardware risk.** Replaces radio firmware and disables stock remote pairing. The developer warns of permanent damage. Tested only on `01.00.1600`. |

## Developer tools and research

Models here identify research targets. Some projects have no working release.

| Project | Goggles | Description |
| --- | --- | --- |
| [OpenDJI](https://github.com/LAP87/OpenDJI) | Multiple platforms | Hardware notes and research on the goggles’ radio and video processing. |
| [OpenG2](https://github.com/unRealityWorks/OpenG2) | ![Goggles 2](badges/g2.svg) | Development framework and tools for Goggles 2. |
| [GxVRX](https://github.com/Twotoz/GxVRX) | ![Goggles 2](badges/g2.svg) ![Goggles 3](badges/g3.svg) | **Experimental**. Analog receiver research. A working receiver for both targets has not been established. |
| [N3Live](https://github.com/brendan779/N3Live) | ![Goggles N3](badges/n3.svg) | Feasibility study for USB live view on macOS. **No working build** according to the README. |
| [Tinkerglass G2 port](https://github.com/tinkerglass-org/tinkerglass/pull/266) | ![Goggles 2](badges/g2.svg) | **Experimental**. Early port excludes analog, aircraft list, PC display and screen casting. |
| [Tinkerglass mod template](https://github.com/tinkerglass-org/tinkerglass-mod-template) | Development | Starter project for writing a mod with menu and configuration entries. |
| [Lua](https://github.com/tinkerglass-org/tinkerglass-mod-lua) | Development | Scripting project. Usage documentation is incomplete. |
| [DPFont](https://github.com/fpv-wtf/dpfont) | File format | Proposed MSP DisplayPort font specification. |

## Archived and legacy projects

| Project | Goggles | Description |
| --- | --- | --- |
| [DVCA](https://github.com/d4rken-org/fpv-dvca) | ![FPV Goggles V1](badges/v1.svg) ![FPV Goggles V2](badges/v2.svg) | **Archived**. Android companion with multi-goggle viewing. |
| [AnalG3N](https://github.com/0x796935/AnalG3N) | ![Goggles 3](badges/g3.svg) | **Archived**. Early analog receiver implementation. Development moved to Tinkerglass. |
| [Analog-N3](https://github.com/TamairNV/analog-n3) | ![Goggles N3](badges/n3.svg) | **Archived**. Discontinued standalone receiver. Its work continues in Tinkerglass. |
| [DJI Virtual Flight](https://support.dji.com/help/content?customId=01700008917&lang=en&re=US&spaceId=17) | ![FPV Goggles V2](badges/v2.svg) ![Goggles 2](badges/g2.svg) ![Goggles Integra](badges/integra.svg) | Legacy mobile simulator. The Windows edition has different controller and headset restrictions. |

## Contributing

[Suggest a project or correction](https://github.com/yconst/awesome-dji-goggles/issues/new) or follow the [contributor guide](CONTRIBUTING.md) to submit a pull request. Please include a first-party link and the exact goggles model.

Independent community directory, unaffiliated with DJI. The [CC0 dedication](LICENSE) covers this list. Each linked project has its own license and pricing.
