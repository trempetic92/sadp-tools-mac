# SADP Tools for macOS

**Discover, configure, monitor, and troubleshoot Hikvision devices — from one native macOS workspace.**

[**Download the latest macOS DMG**](https://github.com/trempetic92/sadp-tools-mac/releases/download/Hikvision/SadpToolsMac-macOS.dmg) · [Releases](https://github.com/trempetic92/sadp-tools-mac/releases/tag/Hikvision)

Built with Flutter, the Hikvision SADP SDK, ISAPI, and native macOS video playback. Designed for installers, integrators, and IT administrators working on local networks.

## Features

| Area | Capabilities |
| --- | --- |
| **Device discovery** | Live SADP discovery; searchable, sortable, customizable device table; model, serial, firmware, IP, MAC, activation and network details; compact overlay and pop-out window. |
| **Activation & networking** | Activate devices; configure static IP, DHCP, gateway, subnet, HTTP/SDK ports; view retry and lock errors. |
| **Credentials & reset** | Per-device credentials stored in macOS Keychain; authorized SADP XML password-reset export/import. |
| **Live View & snapshots** | Native RTSP playback; channel/stream selection; video verification codes where required; ISAPI snapshots saved to Downloads. |
| **Playback & smart search** | Recording playback and intelligent video search, including human/vehicle event navigation where supported. |
| **Smart events** | Capability-driven intrusion, line crossing, region entrance/exit and other analytics; visual rule regions, target sizes, sensitivity, timing, and human/vehicle filters where supported. |
| **Alarm Center** | Event monitoring and management for supported devices. |
| **Security diagnostics** | Non-destructive CVE-2017-7921 snapshot checks and conservative CVE-2021-36260 firmware-risk review on local/private addresses; no command execution or credential extraction. |
| **Compatibility** | ISAPI HTTP Digest/Basic authentication, dynamic device capabilities, and a local WebSDK compatibility proxy. |

> Availability depends on device model, firmware, codec, and exposed ISAPI capabilities. Unsupported features are not guaranteed to work on every device.

## Install

1. Download **SadpToolsMac-macOS.dmg** from the [latest release](https://github.com/trempetic92/sadp-tools-mac/releases/tag/Hikvision).
2. Open the DMG and install the application.
3. Connect your Mac to the device network and launch SADP Tools.

**Platform:** macOS · **Connection:** Local LAN · **Protocols:** SADP, ISAPI, RTSP, HTTP/HTTPS, WebSocket.

## Notes

- SADP discovery requires suitable local-network access; network isolation, firewall rules, or multicast restrictions may prevent discovery.
- Native playback compatibility depends on available codecs and device settings; encrypted streams may require a video verification code.
- Smart-event rules and writable controls vary by camera and firmware.
- Password-reset response XML must come from an authorized Hikvision/support process and match the exported request.
- The macOS native integrations do not automatically support Windows or other platforms.
- Developers building from source need Flutter macOS support, Xcode, native SADP SDK libraries, and the relevant playback dependencies.

## Disclaimer

Independent, unofficial utility; not affiliated with or endorsed by Hikvision. All trademarks belong to their owners. Use only on devices you own or are authorized to manage. Test configuration changes before production use. Security checks are preliminary indicators, not a complete assessment.
