<div align="center">

# ModemSkin

[简体中文](README.md) · **English**

**A carrier-modem-style LuCI theme for OpenWrt / ImmortalWrt**

One theme with three authentic ISP optical-modem skins (China Telecom, China Unicom, China Mobile). Switch and preview instantly from the top-right bar without reloading — built for ucode LuCI (23.05–25.12) with both IPK and APK packages.

[![Release](https://img.shields.io/github/v/release/ohbaby30/luci-theme-modemskin?style=flat-square&label=Release&color=2E8FC0)](https://github.com/ohbaby30/luci-theme-modemskin/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/ohbaby30/luci-theme-modemskin/total?style=flat-square&label=Downloads&color=F08030)](https://github.com/ohbaby30/luci-theme-modemskin/releases)
[![OpenWrt / ImmortalWrt](https://img.shields.io/badge/OpenWrt%20%2F%20ImmortalWrt-23.05%2B%20ucode-00B5E2?style=flat-square)](#compatibility)
[![License](https://img.shields.io/github/license/ohbaby30/luci-theme-modemskin?style=flat-square&label=License&color=5CB6C9)](LICENSE)

[Preview](#preview) · [Why ModemSkin](#why-modemskin) · [Features](#features) · [Compatibility](#compatibility) · [Installation](#installation) · [Usage](#usage) · [FAQ](#faq)

<br>

![ModemSkin live skin switching preview](docs/images/switch-demo.gif)

<sub>Live preview cycling across China Telecom, China Unicom, and China Mobile skins without page reload</sub>

</div>

## Preview

| China Telecom | China Unicom | China Mobile |
| :---: | :---: | :---: |
| ![China Telecom dashboard](docs/images/telecom.jpg) | ![China Unicom dashboard](docs/images/unicom.jpg) | ![China Mobile dashboard](docs/images/mobile.jpg) |
| ![China Telecom login](docs/images/telecom-login.jpg) | ![China Unicom login](docs/images/unicom-login.jpg) | ![China Mobile login](docs/images/mobile-login.jpg) |

<div align="center"><sub>Click any screenshot to view full size. Rendered directly from real theme templates and stylesheets with sample device data.</sub></div>

## Why ModemSkin

If you run OpenWrt or ImmortalWrt on a home gateway or side router, you may prefer a low-profile admin UI that blends in like a standard ISP optical modem rather than a developer dashboard.

Compared with upstream [luci-theme-ctmodem](https://github.com/hakureiyuyuko/luci-theme-ctmodem), ModemSkin introduces four key improvements:

- **Three carrier skins with synced login screen**: Extends the Telecom layout with complete China Unicom and China Mobile skins, keeping the login page matched to your saved skin.
- **Zero-reload live preview**: Switching skins from the top-right bar applies immediately without reloading, preserving unsaved form inputs, active tabs, and open modals until you choose to save.
- **Modern ucode LuCI & dual package formats**: Built natively for OpenWrt / ImmortalWrt 23.05–25.12 ucode LuCI, shipping both IPK (`opkg`) and APK (`apk`) packages for every release.
- **Zero background daemons & safe removal**: No extra background services or listening ports; uninstalling while active automatically falls back to another installed theme so you never lose Web UI access.

## Features

- **Three skins in one**: Switch between Telecom, Unicom, and Mobile from the top-right bar; the login page follows your saved choice.
- **Zero-reload preview**: Preserves form inputs, tabs, and modal dialogs while previewing; save only when satisfied.
- **Full LuCI navigation**: Respects LuCI menus and account ACLs, compatible with both JS views and Lua / CBI pages.
- **Login verification support**: Preserves extra login fields (such as CAPTCHA) provided by LuCI authentication plugins.
- **Responsive layout**: Adapts cleanly to desktop and mobile screens across forms, logs, and dropdown controls.
- **Lightweight footprint**: No extra daemons; skin assets load on demand.

## Compatibility

Requires **ucode-based LuCI** (OpenWrt / ImmortalWrt 23.05 or newer). Legacy Lua-only LuCI theme templates are not supported.

| Package Manager | Format | Release Asset Naming | Typical Firmware |
| --- | --- | --- | --- |
| `opkg` | IPK | `luci-theme-modemskin_<version>_all.ipk` | 23.05, 24.10 |
| `apk` | APK | `luci-theme-modemskin-<version>.apk` | 25.12, SNAPSHOT |

Not sure which package manager your router uses? Run:

```sh
command -v apk opkg
```

## Installation

1. Download the matching `.ipk` or `.apk` package from [Releases](https://github.com/ohbaby30/luci-theme-modemskin/releases/latest) (optionally grab `SHA256SUMS` for checksum verification).
2. Upload the package to `/tmp/` on your router and make sure only one ModemSkin package exists in `/tmp/`.
3. *(Optional)* Verify the SHA-256 digest against the corresponding line in `SHA256SUMS`:

   ```sh
   sha256sum /tmp/luci-theme-modemskin*
   ```

4. Install with the command matching your firmware:

   **IPK firmware (`opkg`)**

   ```sh
   opkg install /tmp/luci-theme-modemskin_*_all.ipk
   ```

   **APK firmware (`apk`)**

   ```sh
   apk add --allow-untrusted /tmp/luci-theme-modemskin-*.apk
   ```

   <details>
   <summary>Or download directly to <code>/tmp/</code> on the router with <code>wget</code></summary>

   Copy the package asset URL from [Releases](https://github.com/ohbaby30/luci-theme-modemskin/releases/latest) and run:

   ```sh
   wget -P /tmp "<Release package URL>"
   ```

   Then follow steps 3 and 4 above to verify and install.

   </details>

5. Go to **System → System → Language and Style**, select **ModemSkin**, then **Save & Apply**.

To upgrade, upload the newer package and run the same install command — your saved skin preference is preserved.

## Usage

| Control | Description |
| --- | --- |
| Skin selector | Choose Telecom, Unicom, or Mobile in the top-right bar for instant preview |
| Save skin | Persist the current skin across refreshes and reboots |
| Revert preview | Restore the last saved skin |
| Quick access | Jump directly to top-level LuCI menus |

Saving requires write permission; read-only accounts can still preview skins.

## FAQ

<details>
<summary><b>Broken layout or stale styles after upgrading</b></summary>

Your browser may be serving cached CSS/JS. Perform a hard refresh: `Ctrl + F5` on Windows / Linux, or `Command + Shift + R` on macOS.

</details>

<details>
<summary><b>ModemSkin does not appear under Language and Style</b></summary>

Log out and log back in to LuCI. If it is still missing, confirm your firmware runs ucode LuCI and that the install command finished without errors.

</details>

<details>
<summary><b>How to uninstall</b></summary>

Switch to another theme in LuCI first, then remove the package:

```sh
# IPK firmware
opkg remove luci-theme-modemskin

# APK firmware
apk del luci-theme-modemskin
```

If ModemSkin is still active, the pre-remove hook automatically switches to another installed theme; if no fallback theme is available, removal aborts to prevent locking you out of LuCI.

</details>

## Credits & License

The China Telecom skin and portions of the code and visual assets originate from [hakureiyuyuko/luci-theme-ctmodem](https://github.com/hakureiyuyuko/luci-theme-ctmodem). ModemSkin builds on that foundation with China Unicom and China Mobile skins and ongoing improvements.

Licensed under the [MIT License](LICENSE). See [NOTICE.md](NOTICE.md) for attribution details and [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md) for third-party license texts.

All brand names and trademarks belong to their respective owners. ModemSkin is an independent theme project and is not affiliated with or endorsed by any telecom carrier.
