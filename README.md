# Utter friend builds

Unsigned installers for early testers. Audio stays on the device. Optional cleanup APIs are off by default.

Download the latest files from [Releases](https://github.com/Ricci91/utter-releases/releases).

| Platform | File | Notes |
| --- | --- | --- |
| macOS Apple Silicon | `Utter_0.1.0_aarch64.dmg` | Right-click the app → Open the first time |
| Windows 10/11 x64 | `Utter_0.1.0_x64-setup.exe` | SmartScreen will warn (unsigned). Install [VC++ 2015–2022 x64](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist) if the app will not start. WebView2 is required (already on most PCs). |
| Ubuntu / Debian x64 | `Utter_0.1.0_amd64.deb` | Built on Ubuntu 22.04. `sudo dpkg -i` then install any missing deps. |

This repository holds binaries only. Source stays in the private `utter` repo.
