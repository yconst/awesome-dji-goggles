# Awesome DJI Goggles [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

Want to fly an analog tiny whoop with your DJI goggles, practice a new line in a simulator, or let a friend watch your flight? Find the software that fits your headset, from a simple USB viewer to plugins that run inside the goggles.

## Contents

- **Fly** · [Practice in a simulator](#simulator-and-desktop-video-in) · [Try analog or digital receivers](#analog-and-digital-receivers) · [Use head tracking](#head-tracking-and-controllers)
- **Share** · [Show a live feed](#live-video-out-and-streaming) · [Add telemetry to recordings](#on-screen-display-and-recordings)
- **Customize** · [Compare platforms](#modding-platforms) · [Visor plugins](#visor-plugins) · [Tinkerglass plugins](#tinkerglass-plugins) · [WTFOS packages](#wtfos-packages)
- **Explore** · [Official DJI software](#official-dji-software) · [Developer tools and research](#developer-tools-and-research) · [Legacy projects](#archived-and-legacy-projects) · [Contribute](#contributing)

> [!NOTE]
> Badge colors identify models. **FPV Goggles V2** and **Goggles 2** are different headsets. Status labels apply to the feature in that row. Small print under a project names its license family or pricing model when known.
>
> Compatibility was reviewed December 29, 2026 using project documentation and linked reports. This directory has no independent hardware tests. Check the exact firmware and aircraft pairing before installing.

## Simulator and desktop video in

For a PC simulator, start with USB mirroring. You can also practice directly on Goggles 3 without a PC.

<details>
<summary>Find a way to send video into your goggles</summary>

| Project | Goggles | Description |
| --- | --- | --- |
| [Goggles Bridge](https://github.com/Ammaar-Alam/goggles-bridge) <br><sub>GPL-3.0</sub> | ![Goggles 2](badges/g2.svg) | Windows or Mac to stock firmware over USB in Virtual Flight mode. Tested on `01.11.00.00`, `01.12.00.00` and `01.14.00.00`. |
| [Goggles Bridge](https://github.com/Ammaar-Alam/goggles-bridge) <br><sub>GPL-3.0</sub> | ![Goggles Integra](badges/integra.svg) | Windows or Mac to stock firmware over USB. Tested on `01.09.00.00`. |
| [Shramko Goggles Link](https://github.com/AndriiShramko/shramko-goggles-link) <br><sub>AGPL-3.0</sub> | ![Goggles 3](badges/g3.svg) · `01.00.1300`, `01.00.1400`, `01.00.1600` | Mirrors a PC desktop or simulator over USB. Head tracking is confirmed only on Goggles 3. |
| [Shramko Goggles Link](https://github.com/AndriiShramko/shramko-goggles-link) <br><sub>AGPL-3.0</sub> | ![Goggles Integra](badges/integra.svg) · `01.09.00.00` | Mirrors a PC desktop or simulator over USB without head tracking. |
| [Shramko Goggles Link](https://github.com/AndriiShramko/shramko-goggles-link) <br><sub>AGPL-3.0</sub> | ![Goggles 2](badges/g2.svg) ![Goggles N3](badges/n3.svg) (N3 firmware `01.00.0900`) | ![Beta](badges/beta.svg) PC display over USB. |
| [DJI Goggles N3 PC Stream](https://github.com/ArmasF31/dji-goggles-n3-pc-stream) <br><sub>MIT</sub> | ![Goggles N3](badges/n3.svg) · `01.00.09.00` | Streams a Windows desktop or simulator over USB at up to 1080p60. The author tested only the firmware shown, spelled as documented upstream. |
| [Goggles Cast](https://github.com/baldden/goggles-cast) <br><sub>GPL-3.0</sub> | ![Goggles 2](badges/g2.svg) ![Goggles Integra](badges/integra.svg) | Mirror a Windows desktop over USB. |
| [GoggleCast](https://github.com/beaver-fpv/GoggleCast) <br><sub>MIT</sub> | ![Goggles 3](badges/g3.svg) | Send Windows video and audio over DLNA. Goggles 2 compatibility remains untested. |
| [Goggles 2 Android Bridge](https://github.com/devilcg/goggles2-android-bridge) <br><sub>GPL-3.0</sub> | ![Goggles 2](badges/g2.svg) | Use an Android phone to feed camera or external USB receiver video into stock goggles. |
| [DJI Moonlight](https://github.com/fpv-wtf/dji-moonlight-shim) <br><sub>GPL-3.0</sub> | FPV Goggles · revision unspecified | Stream PC games over USB through WTFOS. |
| [StickTime](https://github.com/guerradr/tinkerglass-mod-sticktime) <br><sub>AGPL-3.0</sub> | ![Goggles 3](badges/g3.svg) | ![Beta](badges/beta.svg) Practice in a simulator running directly on the goggles with Tinkerglass. Development preview. |

</details>

## Live video out and streaming

Show someone your flight on a phone, bring a clean feed into OBS or connect a spectator monitor.

<details>
<summary>Choose a viewer, recorder or streaming server</summary>

| Project | Goggles | Description |
| --- | --- | --- |
| [DJI Goggles Bridge](https://github.com/Evols/dji-goggles-bridge) <br><sub>CC-BY-4.0</sub> | ![Goggles 3](badges/g3.svg) | Desktop viewer, OBS or another application via a frame server. |
| [DJI Goggles Bridge for V2](https://github.com/Evols/dji-goggles-bridge) <br><sub>CC-BY-4.0</sub> | ![FPV Goggles V2](badges/v2.svg) | Confirmed with O3 on Windows. Original Air Unit, Vista, DJI FPV drone and Avata pairings remain unverified by the maintainer. Excludes analog AV-IN and Goggles 2. |
| [FPV Studio](https://github.com/knpuma/goggle-3-liveview) <br><sub>AGPL-3.0</sub> | ![Goggles 3](badges/g3.svg) | macOS or Windows with multi-view, lap timing, MP4 recording and clean OBS output. |
| [YStreamer](https://github.com/YLabs-FPV/YStreamer) <br><sub>GPL-3.0</sub> | ![Goggles 2](badges/g2.svg) ![Goggles Integra](badges/integra.svg) ![Goggles 3](badges/g3.svg) ![Goggles N3](badges/n3.svg) | Raspberry Pi 4B for HDMI monitors, browser viewing and network streams. Camera controls and battery/link data are available. |
| [YStreamer](https://github.com/YLabs-FPV/YStreamer) <br><sub>GPL-3.0</sub> | ![FPV Goggles V1](badges/v1.svg) ![FPV Goggles V2](badges/v2.svg) | ![Experimental](badges/experimental.svg) USB-A video only. No camera controls or battery/link data. |
| [DigiView](https://github.com/fpvout/DigiView-Android) <br><sub>MIT</sub> | ![FPV Goggles V1](badges/v1.svg) ![FPV Goggles V2](badges/v2.svg) | Android phone or tablet connected over USB. |
| [IM-LINK](https://github.com/IMFPV/IM-LINK) <br><sub>MIT</sub> | ![Goggles 3](badges/g3.svg) | View, replay and record on Windows, macOS or Linux over Wi-Fi or USB. Includes OBS integration. |
| [IM-TAP](https://github.com/IMFPV/IM-TAP) <br><sub>AGPL-3.0</sub> | ![Goggles 3](badges/g3.svg) | ![Experimental](badges/experimental.svg) Send native O4 video to IM-LINK. Tested on `01.00.16.00` as written upstream. |
| [IM-TAP](https://github.com/IMFPV/IM-TAP) <br><sub>AGPL-3.0</sub> | ![Goggles Integra](badges/integra.svg) | ![Experimental](badges/experimental.svg) Send native video from an O4 Air Unit to IM-LINK. Requires a separate Integra setup. |
| [SquirrelReceiver](https://github.com/xNuclearSquirrel/SquirrelReceiver) <br><sub>Free / Pro</sub> | ![Goggles 3](badges/g3.svg) | Receive Wi-Fi live view on Windows. Wired USB reception requires Pro. |
| [Third Eye](https://github.com/wllm-rbnt/third-eye) <br><sub>MIT</sub> | ![Goggles 3](badges/g3.svg) | Receive the H.264 feed over USB on Linux. |
| [Cosmostreamer](https://cosmostreamer.com/products/djigoggles2/) <br><sub>Commercial</sub> | ![Goggles 2](badges/g2.svg) ![Goggles Integra](badges/integra.svg) ![Goggles 3](badges/g3.svg) ![Goggles N3](badges/n3.svg) | Send video to a display or network stream using dedicated hardware or a supported Raspberry Pi. |
| [Cosmostreamer](https://cosmostreamer.com/products/djigoggles2/) <br><sub>Commercial</sub> | ![FPV Goggles V1](badges/v1.svg) ![FPV Goggles V2](badges/v2.svg) | Receive video without remote camera adjustments. |
| [TW Streamer Hub](https://apps.apple.com/us/app/tw-streamer/id6810510548) | ![Goggles 3](badges/g3.svg) ![FPV Goggles V1](badges/v1.svg) ![FPV Goggles V2](badges/v2.svg) | Relay USB video from a Mac to OBS, VLC or a broadcast network. |
| [DigiView SBC](https://github.com/fpvout/DigiView-SBC) <br><sub>GPL-3.0</sub> | ![FPV Goggles V1](badges/v1.svg) ![FPV Goggles V2](badges/v2.svg) | Display USB video through a Raspberry Pi. |
| [VOC Web](https://github.com/fpv-wtf/voc-web) | FPV Goggles · revision unspecified | Browser-based video output project. |
| [Screen Cast Viewer](https://github.com/szkocot/tinkerglass-screencast-viewer) <br><sub>MIT</sub> | ![Goggles 3](badges/g3.svg) | Watch Tinkerglass Screen Cast on Apple silicon or through a browser and local bridge. |
| [Phone Cast](https://github.com/BoxThatBeat/tinkerglass-phone-cast) | ![Goggles 3](badges/g3.svg) | ![Proof of concept](badges/proof-of-concept.svg) Relay Tinkerglass Screen Cast through a computer to a phone browser. |

</details>

## On-screen display and recordings

Keep telemetry visible while flying or add it back to a recording after landing.

<details>
<summary>Browse OSD and recording tools</summary>

| Project | Goggles | Description |
| --- | --- | --- |
| [MSP-OSD](https://github.com/fpv-wtf/msp-osd) <br><sub>GPL-3.0</sub> | ![FPV Goggles V1](badges/v1.svg) ![FPV Goggles V2](badges/v2.svg) | Displays flight-controller telemetry using WTFOS and a compatible air unit. Can save the OSD separately alongside a recording. For V2 with O3, see the [separate O3 package](https://github.com/xNuclearSquirrel/o3-multipage-osd). |
| [HD FPV Video Tool](https://github.com/shellixyz/hd_fpv_video_tool) <br><sub>GPL-2.0</sub> | File-based | Generates overlay frames from MSP-OSD `.osd` files or burns telemetry into video on Unix-like systems. No goggles connection required. |
| [O3 Overlay Tool](https://github.com/xNuclearSquirrel/O3_OverlayTool) | File-based | Render O3 `.osd` data onto video. The author recommends the air unit recording for best results. |
| [WTFOsd](https://gitlab.com/timod/WTFOsd) | File-based | Work with recorded WTFOS telemetry overlays. |

</details>

## Analog and digital receivers

Want to fly an analog whoop with the goggles you already own? Check the receiver builds below and the analog options in [platforms](#modding-platforms), [Visor](#visor-plugins) and [Tinkerglass](#tinkerglass-plugins).

> [!IMPORTANT]
> **Before updating for analog FPV**, check your specific mod. [The December firmware comparison](https://oscarliang.com/dji-goggles-mods/) lists Goggles 3 `01.00.1600` and N3 `01.00.0900` for several mods. It does not establish support for Goggles 3 `01.00.1700` or N3 `01.00.1500`.

<details>
<summary>Explore internal receivers and digital experiments</summary>

| Project | Goggles | Description |
| --- | --- | --- |
| [Raven](https://github.com/raven-analog/raven) | ![Goggles 3](badges/g3.svg) · `01.00.1600` | ![Beta](badges/beta.svg) Combines four antennas for analog reception with picture controls and DVR. [N3 work is paused](https://oscarliang.com/dji-goggles-mods/). |
| [OpenN3Display](https://github.com/nitinbngowda/OpenN3Display) <br><sub>GPL-3.0</sub> | ![Goggles N3](badges/n3.svg) · `01.00.0900` | ![Experimental](badges/experimental.svg) Receive and record analog video or display a Windows simulator over USB. |
| [Shramko Analog FPV Link](https://github.com/AndriiShramko/shramko-analog-fpv-link) <br><sub>AGPL-3.0</sub> | ![Goggles 3](badges/g3.svg) | ![Alpha](badges/alpha.svg) 5.8 GHz receiver. The project documents different modes for `01.00.1400` and `01.00.1600`. |
| [Shramko Analog FPV Link releases](https://github.com/AndriiShramko/shramko-analog-fpv-link/releases) <br><sub>AGPL-3.0</sub> | ![Goggles 2](badges/g2.svg) | ![Experimental](badges/experimental.svg) temporary trial in v0.6.0-alpha. |
| [Shramko Analog FPV Link releases](https://github.com/AndriiShramko/shramko-analog-fpv-link/releases) <br><sub>AGPL-3.0</sub> | ![Goggles N3](badges/n3.svg) · `01.00.0900` | The v0.7.0-alpha package was **untested by the authors** at release. |
| [OpenOFDM](https://github.com/OpenOFDM/openofdm) <br><sub>AGPL-3.0</sub> | ![Goggles 3](badges/g3.svg) | ![Experimental](badges/experimental.svg) Receive HDZero-compatible digital video through the built-in radio with Tinkerglass. Receive only. |
| [fpvOS for Tinkerglass](https://github.com/bkleiner/tinkerglass-mod-fpvos) <br><sub>AGPL-3.0</sub> | ![Goggles 3](badges/g3.svg) · `01.00.1600` | ![Alpha](badges/alpha.svg) Open8030 link tested with one BETAFPV P1 AIO. The author reports short flights only. |
| [fpvOS for Tinkerglass](https://github.com/bkleiner/tinkerglass-mod-fpvos) <br><sub>AGPL-3.0</sub> | ![Goggles N3](badges/n3.svg) · `01.00.0900` | ![Experimental](badges/experimental.svg) **Untested** on N3 hardware according to the developer. |
| [Internal analog SDR](https://github.com/neonlightzz/goggles-v2-analog-sdr) <br><sub>MIT</sub> | ![FPV Goggles V2](badges/v2.svg) | ![Proof of concept](badges/proof-of-concept.svg) Demonstrates live analog color video. [Tests showed incomplete frames](https://oscarliang.com/dji-goggles-mods/). |

</details>

## Modding platforms

Choose a platform for your headset before browsing individual plugins. Read the firmware requirements first.

<details>
<summary>Compare platforms by headset</summary>

| Project | Goggles | Description |
| --- | --- | --- |
| [Visor](https://visor.technology/) <br><sub>Commercial</sub> | ![Goggles 3](badges/g3.svg) · `01.00.1600` | [Paid analog receiver plugin](https://oscarliang.com/dji-goggles-3-visor-analog-review/) using the built-in radio. This entry covers analog reception only. |
| [Tinkerglass](https://tinkerglass.org/about/) · [Source](https://github.com/tinkerglass-org/tinkerglass) <br><sub>AGPL-3.0</sub> | ![Goggles 3](badges/g3.svg) · validated on `01.00.1600` | ![Experimental](badges/experimental.svg) mod platform with analog reception, custom fonts and PC display. |
| [Tinkerglass for N3](https://github.com/tinkerglass-org/tinkerglass) <br><sub>AGPL-3.0</sub> | ![Goggles N3](badges/n3.svg) · `01.00.0900` only | ![Experimental](badges/experimental.svg) [Analog reception is reported](https://oscarliang.com/dji-goggles-mods/). Check each other mod separately. |
| [HaloOS](https://halo.racecopter.io/) | ![Goggles 2](badges/g2.svg) | ![Beta](badges/beta.svg) Native analog reception in [public beta](https://oscarliang.com/dji-goggles-mods/). [HDMI input](https://halo.racecopter.io/hdmi-in.html) requires a USB capture card. |
| [HaloOS](https://halo.racecopter.io/analog.html) | ![Goggles Integra](badges/integra.svg) | ![Experimental](badges/experimental.svg) [Limited test access](https://oscarliang.com/dji-goggles-mods/) for native analog and DVR. Wi-Fi and Bluetooth features differ from Goggles 2. |
| [OpenG3](https://github.com/LeZed97/OpenG3) <br><sub>AGPL-3.0</sub> | ![Goggles 3](badges/g3.svg) | ![Experimental](badges/experimental.svg) Customize menus, themes and overlays. The developer tested with an Avata 2. |
| [OpenGoggles](https://github.com/morrob955/OpenGoggles) <br><sub>Mixed licenses</sub> | ![Goggles 3](badges/g3.svg) | ![Experimental](badges/experimental.svg) Adds analog reception and custom menus. Persistent installation changes a system file. |
| [WTFOS](https://github.com/fpv-wtf/wtfos) · [Configurator](https://github.com/fpv-wtf/wtfos-configurator) <br><sub>MIT</sub> | ![FPV Goggles V1](badges/v1.svg) ![FPV Goggles V2](badges/v2.svg) | Software overlay and package manager. Configurator installation requires compatible firmware. See the separate V1 and V2 requirements upstream. |

Choosing between Visor and Tinkerglass? [Joshua Bardwell’s side-by-side test](https://www.fpvknowitall.com/visor-vs-tinkerglass-dji-goggles-3/) compares analog reception, video output and Windows driver requirements.

</details>

## Visor plugins

Browse the [marketplace](https://visor.technology/) for current availability. The [plugin overview](https://derafpv.com/blog/dji-goggles-3-visor-mod-custom-osd-video-out/) distinguishes bundled settings from paid add-ons.

<details>
<summary>Explore Visor features for Goggles 3</summary>

| Project | Goggles | Description |
| --- | --- | --- |
| [Core tweaks](https://visor.technology/) <br><sub>Commercial</sub> | ![Goggles 3](badges/g3.svg) | Change themes and menu sounds. Bundled with plugin purchases. |
| [Font Engine](https://visor.technology/) <br><sub>Commercial</sub> | ![Goggles 3](badges/g3.svg) | Load custom fonts for flight-controller telemetry. |
| [Sim Display](https://visor.technology/) <br><sub>Commercial</sub> | ![Goggles 3](badges/g3.svg) | Send a PC simulator window to the goggles. |
| [Camera PiP](https://visor.technology/) <br><sub>Commercial</sub> | ![Goggles 3](badges/g3.svg) | Keep a small Real View camera feed beside the flight view. |
| [Analog VRX](https://visor.technology/) <br><sub>Commercial</sub> | ![Goggles 3](badges/g3.svg) | ![Beta](badges/beta.svg) Receive analog video, scan channels and record to DVR. See the [flight test](https://oscarliang.com/dji-goggles-3-visor-analog-review/). |
| [Native Video Output](https://visor.technology/) <br><sub>Commercial</sub> | ![Goggles 3](badges/g3.svg) | Send the encoded video feed to a computer. |
| [Mobile Bitrate](https://visor.technology/) <br><sub>Commercial</sub> | ![Goggles 3](badges/g3.svg) | **Announced** in the overview. Check availability before purchase. |

</details>

## Tinkerglass plugins

Start with the [official catalog](https://tinkerglass.org/mods/). The [development build](https://dev.tinkerglass.org/) and [community review queue](https://github.com/tinkerglass-org/tinkerglass-mods/issues) also contain work in progress. A submission does not imply approval. See also [controllers](#head-tracking-and-controllers) and [digital receivers](#analog-and-digital-receivers).

<details>
<summary>Browse display, audio, video and field tools</summary>

| Project | Goggles | Description |
| --- | --- | --- |
| [Aircraft List](https://github.com/tinkerglass-org/tinkerglass-mod-aircraft-list) <br><sub>AGPL-3.0</sub> | ![Goggles 3](badges/g3.svg) ![Goggles N3](badges/n3.svg) | Hide unused aircraft from the selection menu. |
| [Background](https://github.com/tinkerglass-org/tinkerglass-mod-background) <br><sub>AGPL-3.0</sub> | ![Goggles 3](badges/g3.svg) ![Goggles N3](badges/n3.svg) | Choose a home screen background or upload an image. |
| [Themes](https://github.com/tinkerglass-org/tinkerglass-mod-themes) <br><sub>AGPL-3.0</sub> | ![Goggles 3](badges/g3.svg) ![Goggles N3](badges/n3.svg) | Match menu and console colors. |
| [Sounds](https://github.com/tinkerglass-org/tinkerglass-mod-sounds) <br><sub>AGPL-3.0</sub> | ![Goggles 3](badges/g3.svg) | Replace button clicks with quieter sounds or chimes. |
| [OSD Fonts](https://github.com/tinkerglass-org/tinkerglass-mod-osd-fonts) <br><sub>AGPL-3.0</sub> | ![Goggles 3](badges/g3.svg) | Choose fonts for goggles readouts and Betaflight or INAV overlays. |
| [Quality of Life](https://github.com/tinkerglass-org/tinkerglass-mod-qol) <br><sub>AGPL-3.0</sub> | ![Goggles 3](badges/g3.svg) | Toggle individual menu and display preferences. |
| [Real View Wide](https://github.com/tinkerglass-org/tinkerglass-mod-realview-wide) <br><sub>AGPL-3.0</sub> | ![Goggles 3](badges/g3.svg) | Widen the view from the outward-facing camera. |
| [Analog FPV](https://github.com/tinkerglass-org/tinkerglass-mod-analog) <br><sub>AGPL-3.0</sub> | ![Goggles 3](badges/g3.svg) | ![Stable](badges/stable.svg) The plugin README calls `01.00.1600` build 38460 stable. The [web catalog](https://tinkerglass.org/mods/) still labels it beta. |
| [Analog FPV](https://github.com/tinkerglass-org/tinkerglass-mod-analog) <br><sub>AGPL-3.0</sub> | ![Goggles N3](badges/n3.svg) | ![Experimental](badges/experimental.svg) The [development build](https://oscarliang.com/dji-goggles-mods/) covers `01.00.0900`. The public catalog still describes the G3 version. |
| [Network](https://github.com/tinkerglass-org/tinkerglass-mod-network) <br><sub>AGPL-3.0</sub> | ![Goggles 3](badges/g3.svg) | ![Beta](badges/beta.svg) Join Wi-Fi or create a hotspot. See [platform differences](https://github.com/tinkerglass-org/tinkerglass/blob/main/docs/platforms.md) before choosing network mods. |
| [PC Display](https://github.com/tinkerglass-org/tinkerglass-mod-pcdisplay) <br><sub>AGPL-3.0</sub> | ![Goggles 3](badges/g3.svg) | Mirror a computer over USB with head tracking. |
| [PC Sim N3](https://github.com/vsserafim/tinkerglass-mod-pcsim-n3) <br><sub>AGPL-3.0</sub> | ![Goggles N3](badges/n3.svg) | ![Experimental](badges/experimental.svg) Display a PC simulator over USB on `01.00.0900`. No sound or head tracking. |
| [Screen Cast](https://github.com/tinkerglass-org/tinkerglass-mod-screencast) <br><sub>AGPL-3.0</sub> | ![Goggles 3](badges/g3.svg) | ![Beta](badges/beta.svg) Forward the aircraft view to a PC over USB or a network. |
| [Raw Stream](https://github.com/felizey/tinkerglass-mod-raw-stream) <br><sub>AGPL-3.0</sub> | ![Goggles 3](badges/g3.svg) | ![Experimental](badges/experimental.svg) Stream video from the goggles to a computer. |
| [HUD](https://github.com/evan-zubov/tinkerglass-mod-hud) <br><sub>AGPL-3.0</sub> | ![Goggles 3](badges/g3.svg) | ![Beta](badges/beta.svg) Overlay attitude, heading, speed and altitude. |
| [LUT](https://github.com/skermiebroTech/tinkerglass-mod-lut) <br><sub>AGPL-3.0</sub> | ![Goggles 3](badges/g3.svg) | ![Experimental](badges/experimental.svg) Preview color grading on the live image. |
| [Defogger](https://github.com/capyplivl/tinkerglass-mod-defogger) <br><sub>AGPL-3.0</sub> | ![Goggles 3](badges/g3.svg) | Automatically engage the high-speed fan for lens defogging. |
| [Bluetooth Headphones](https://github.com/Kristian-Buriasco/tinkerglass-mod-headphones) <br><sub>AGPL-3.0</sub> | ![Goggles 3](badges/g3.svg) | ![Alpha](badges/alpha.svg) Listen to album playback and system sounds through Bluetooth headphones. |
| [Thermal Camera](https://github.com/zoladkow/tinkerglass-mod-thermalcam) <br><sub>AGPL-3.0</sub> | ![Goggles N3](badges/n3.svg) | ![Beta](badges/beta.svg) View a connected Topdon TM033 USB-C thermal camera. Tested on `01.00.0900`. |
| [GoggleCam](https://github.com/LAP87/tinkerglass-mod-gogglecam) <br><sub>AGPL-3.0</sub> | ![Goggles N3](badges/n3.svg) | Logitech C920 webcam viewer. Author reports `01.00.1300`, outside the platform’s published N3 target. Verify before use. |
| [FlightDeck](https://github.com/kalabayevaltair/tinkerglass-mod-flightdeck) <br><sub>AGPL-3.0</sub> | ![Goggles 3](badges/g3.svg) | Display a health bar and a preflight checklist. |
| [BFConfig](https://github.com/kalabayevaltair/tinkerglass-mod-bfconfig) <br><sub>AGPL-3.0</sub> | ![Goggles 3](badges/g3.svg) | ![Alpha](badges/alpha.svg) Betaflight configuration interface. Tested with a mock controller only, pending a live USB test. |
| [Model Finder](https://github.com/gerdluthe/tinkerglass-mod-model-finder) <br><sub>AGPL-3.0</sub> | ![Goggles 3](badges/g3.svg) | ![Alpha](badges/alpha.svg) Turn the last GPS position into a phone-readable QR code. **Untested** on physical goggles. |
| [RF Scope](https://github.com/Riebart/tinkerglass-mod-rfscope) <br><sub>AGPL-3.0</sub> | Tinkerglass · revision unspecified | ![Experimental](badges/experimental.svg) Spectrum viewer proposal. The README still contains template text. Hardware support is unverified. |
| [Doom](https://github.com/tinkerglass-org/tinkerglass-mod-doom) <br><sub>GPL-2.0</sub> | ![Goggles 3](badges/g3.svg) | Play on the headset using head movement to aim. The developer distinguishes tested builds from experimental controls. |

</details>

## WTFOS packages

For the original DJI FPV family, check the [package registry](https://github.com/fpv-wtf/opkg-repo) and each package’s requirements.

<details>
<summary>Browse legacy extensions</summary>

| Project | Goggles | Description |
| --- | --- | --- |
| [O3 Multipage OSD](https://github.com/xNuclearSquirrel/o3-multipage-osd) <br><sub>GPL-3.0</sub> | ![FPV Goggles V2](badges/v2.svg) | Use multiple telemetry pages with an O3 Air Unit. |
| [Battery Config](https://github.com/btastic/goggles-battery-config) <br><sub>GPL-3.0</sub> | ![FPV Goggles V1](badges/v1.svg) ![FPV Goggles V2](badges/v2.svg) | Adjust the low-battery warning thresholds. |
| [Live Audio](https://github.com/shambler123/wtf_dji_fpv_live_audio) <br><sub>MIT</sub> | ![FPV Goggles V1](badges/v1.svg) | Listen to the original Air Unit microphone. Excludes Vista and Runcam Link. |
| [AV-IN Mods](https://github.com/d3vl/wtfos-avin-mods) <br><sub>MIT</sub> | FPV Goggles · revision unspecified | Choose the video standard and behavior on signal loss. |
| [AV-IN Startup](https://github.com/emulamer/avin-startup) <br><sub>GPL-3.0</sub> | FPV Goggles · revision unspecified | Start in analog input mode. |
| [Auto Record](https://github.com/loudnl/wtfos-auto-record) <br><sub>MIT</sub> | FPV Goggles · revision unspecified | Start recording automatically. |
| [Image Changer](https://github.com/d3vl/wtfos-image-changer) <br><sub>MIT</sub> | FPV Goggles · revision unspecified | Replace splash and screensaver images. |
| [Image Configurator](https://github.com/d3vl/wtfos-image-configurator) <br><sub>MIT</sub> | FPV Goggles · revision unspecified | Configure custom imagery. |
| [WTFOS Tweaks](https://github.com/fpv-wtf/wtfos-tweaks) <br><sub>MIT</sub> | FPV Goggles · revision unspecified | System preferences and binding fixes. |
| [Modloader](https://github.com/fpv-wtf/wtfos-modloader) <br><sub>MIT</sub> | ![FPV Goggles V1](badges/v1.svg) ![FPV Goggles V2](badges/v2.svg) | Load extensions into supported goggles applications. |
| [Doom for DJI](https://github.com/fpv-wtf/dfbdoom) | ![FPV Goggles V2](badges/v2.svg) | ![Experimental](badges/experimental.svg) On-device game port. The author reports testing on V2 only. |

</details>

## Head tracking and controllers

Use headset motion in a simulator or link an ExpressLRS radio to a Tinkerglass mod.

<details>
<summary>Compare controller and tracking integrations</summary>

| Project | Goggles | Description |
| --- | --- | --- |
| [Eyepiece PC](https://github.com/tinkerglass-org/eyepiece-pc) <br><sub>AGPL-3.0</sub> | ![Goggles 3](badges/g3.svg) | Send a PC display over USB and receive head tracking from the goggles. |
| [ELRS Joy](https://github.com/guerradr/tinkerglass-mod-elrs_joy) <br><sub>AGPL-3.0</sub> | ![Goggles 3](badges/g3.svg) | ![Beta](badges/beta.svg) Use an ExpressLRS Wi-Fi joystick with compatible mods. |
| [ELRS Backpack](https://github.com/FLORIANSV35/tinkerglass-mod-backpack) <br><sub>AGPL-3.0</sub> | Tinkerglass · Wi-Fi required | ![Beta](badges/beta.svg) Follow radio channel changes and the DVR switch over Wi-Fi. |
| [RC Bridge](https://github.com/Jm9798/tinkerglass-mod-rc_bridge) <br><sub>AGPL-3.0</sub> | ![Goggles 3](badges/g3.svg) | ![Alpha](badges/alpha.svg) **Hardware risk.** Replaces radio firmware and disables stock remote pairing. The developer warns of permanent damage. Tested only on `01.00.1600`. |

</details>

## Official DJI software

Check your aircraft pairing and the correct application edition before updating.

<details>
<summary>Find firmware utilities and DJI manuals</summary>

| Project | Goggles | Description |
| --- | --- | --- |
| [DJI Fly](https://www.dji.com/downloads/djiapp/dji-fly) | ![Goggles 2](badges/g2.svg) ![Goggles Integra](badges/integra.svg) ![Goggles 3](badges/g3.svg) ![Goggles N3](badges/n3.svg) ![FPV Goggles V2](badges/v2.svg) (V2 with DJI Avata) | Mobile firmware updates with a compatible aircraft. Live viewing depends on the aircraft and goggles pairing. |
| [DJI Assistant 2 (Consumer Drones Series)](https://www.dji.com/downloads/softwares/dji-assistant-2-consumer-drones-series) | ![Goggles 2](badges/g2.svg) ![Goggles Integra](badges/integra.svg) ![Goggles 3](badges/g3.svg) ![Goggles N3](badges/n3.svg) ![FPV Goggles V2](badges/v2.svg) (V2 with DJI Avata) | Desktop firmware updates. Check the edition specified in your model’s manual. |

DJI firmware references cover [Goggles 3](https://dl.djicdn.com/downloads/DJI_Goggles_3/DJI_Goggles_3_User_Manual_EN.pdf#page=35), [Goggles N3](https://dl.djicdn.com/downloads/DJI_Goggles_N3/DJI_Goggles_N3_User_Manual_en.pdf#page=25), [Goggles 2](https://dl.djicdn.com/downloads/DJI_Goggles_2/User_Manual/20230428/DJI_Goggles_2_User_Manual_v1.0_en.pdf#page=44), [Goggles Integra](https://dl.djicdn.com/downloads/DJI_Goggles_Integra/20230328/DJI_Goggles_Integra_User_Manual_EN.pdf) and [FPV Goggles V2 with DJI Avata](https://dl.djicdn.com/downloads/DJI_Avata/20230328/DJI_Avata_Release_Notes_en.pdf#page=2). Follow the relevant manual for which devices to connect.

</details>

## Developer tools and research

These projects include specifications, prototypes and unfinished ports. A model here identifies the research target.

<details>
<summary>Explore development projects</summary>

| Project | Goggles | Description |
| --- | --- | --- |
| [voc-poc](https://github.com/fpv-wtf/voc-poc) <br><sub>MIT</sub> | DJI FPV Goggles (revision unspecified) | ![Proof of concept](badges/proof-of-concept.svg) USB video output for developers building their own viewer. |
| [OpenDJI](https://github.com/LAP87/OpenDJI) <br><sub>MIT</sub> | Multiple platforms | Hardware notes and research on the goggles’ radio and video processing. |
| [OpenG2](https://github.com/unRealityWorks/OpenG2) <br><sub>MIT</sub> | ![Goggles 2](badges/g2.svg) | Development framework and tools for Goggles 2. |
| [GxVRX](https://github.com/Twotoz/GxVRX) | ![Goggles 2](badges/g2.svg) ![Goggles 3](badges/g3.svg) | ![Experimental](badges/experimental.svg) Analog receiver research. A working receiver for both targets has not been established. |
| [N3Live](https://github.com/brendan779/N3Live) | ![Goggles N3](badges/n3.svg) | Feasibility study for USB live view on macOS. **No working build** according to the README. |
| [Tinkerglass G2 port](https://github.com/tinkerglass-org/tinkerglass/pull/266) | ![Goggles 2](badges/g2.svg) | ![Experimental](badges/experimental.svg) Early port excludes analog, aircraft list, PC display and screen casting. |
| [Tinkerglass mod template](https://github.com/tinkerglass-org/tinkerglass-mod-template) <br><sub>AGPL-3.0</sub> | Development | Starter project for writing a mod with menu and configuration entries. |
| [Lua](https://github.com/tinkerglass-org/tinkerglass-mod-lua) <br><sub>AGPL-3.0</sub> | Development | Scripting project. Usage documentation is incomplete. |
| [DPFont](https://github.com/fpv-wtf/dpfont) | File format | Proposed MSP DisplayPort font specification. |

</details>

## Archived and legacy projects

These projects are useful for older setups or for tracing where a newer tool came from.

<details>
<summary>Show older releases and discontinued work</summary>

| Project | Goggles | Description |
| --- | --- | --- |
| [DVCA](https://github.com/d4rken-org/fpv-dvca) <br><sub>GPL-3.0</sub> | ![FPV Goggles V1](badges/v1.svg) ![FPV Goggles V2](badges/v2.svg) | ![Archived](badges/archived.svg) Android companion with multi-goggle viewing. |
| [AnalG3N](https://github.com/0x796935/AnalG3N) <br><sub>GPL-3.0</sub> | ![Goggles 3](badges/g3.svg) | ![Archived](badges/archived.svg) Early analog receiver implementation. Development moved to Tinkerglass. |
| [Analog-N3](https://github.com/TamairNV/analog-n3) <br><sub>GPL-3.0</sub> | ![Goggles N3](badges/n3.svg) | ![Archived](badges/archived.svg) Discontinued standalone receiver. Its work continues in Tinkerglass. |
| [DJI Virtual Flight](https://support.dji.com/help/content?customId=01700008917&lang=en&re=US&spaceId=17) | ![FPV Goggles V2](badges/v2.svg) ![Goggles 2](badges/g2.svg) ![Goggles Integra](badges/integra.svg) | Legacy mobile simulator. The Windows edition has different controller and headset restrictions. |

</details>

## Contributing

[Suggest a project or correction](https://github.com/yconst/awesome-dji-goggles/issues/new) or follow the [contributor guide](CONTRIBUTING.md) to submit a pull request. Please include a first-party link and the exact goggles model.

Independent community directory, unaffiliated with DJI. The [CC0 dedication](LICENSE) covers this list. Each linked project has its own license and pricing.
