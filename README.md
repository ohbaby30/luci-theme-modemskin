<div align="center">

# ModemSkin

**简体中文** · [English](README.en.md)

**为 OpenWrt / ImmortalWrt 打造的三运营商光猫伪装风格 LuCI 主题**

一套主题内置中国电信、中国联通、中国移动三套光猫外观，右上角无刷新秒切预览，原生适配 ucode LuCI（23.05–25.12），同时提供 IPK 与 APK 双格式安装包。

[![Release](https://img.shields.io/github/v/release/ohbaby30/luci-theme-modemskin?style=flat-square&label=Release&color=2E8FC0)](https://github.com/ohbaby30/luci-theme-modemskin/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/ohbaby30/luci-theme-modemskin/total?style=flat-square&label=Downloads&color=F08030)](https://github.com/ohbaby30/luci-theme-modemskin/releases)
[![OpenWrt / ImmortalWrt](https://img.shields.io/badge/OpenWrt%20%2F%20ImmortalWrt-23.05%2B%20ucode-00B5E2?style=flat-square)](#兼容性)
[![License](https://img.shields.io/github/license/ohbaby30/luci-theme-modemskin?style=flat-square&label=License&color=5CB6C9)](LICENSE)

[界面预览](#界面预览) · [为什么做 ModemSkin](#为什么做-modemskin) · [功能特性](#功能特性) · [兼容性](#兼容性) · [安装](#安装) · [使用](#使用) · [常见问题](#常见问题)

<br>

![ModemSkin 三套光猫外观无刷新切换预览](docs/images/switch-demo.gif)

<sub>中国电信 / 中国联通 / 中国移动三套外观循环切换预览（右上角下拉即时切换，无需刷新页面）</sub>

</div>

## 界面预览

| 中国电信 | 中国联通 | 中国移动 |
| :---: | :---: | :---: |
| ![电信外观主界面](docs/images/telecom.jpg) | ![联通外观主界面](docs/images/unicom.jpg) | ![移动外观主界面](docs/images/mobile.jpg) |
| ![电信外观登录页](docs/images/telecom-login.jpg) | ![联通外观登录页](docs/images/unicom-login.jpg) | ![移动外观登录页](docs/images/mobile-login.jpg) |

<div align="center"><sub>点击图片可查看大图。界面由主题实际模板与样式生成，设备信息为示例数据。</sub></div>

## 为什么做 ModemSkin

很多家庭软路由或旁路由只希望管理后台尽量低调、贴近普通运营商光猫的观感，日常维护自然不显眼，同时也方便习惯传统光猫界面的用户上手。

相比上游 [luci-theme-ctmodem](https://github.com/hakureiyuyuko/luci-theme-ctmodem)，ModemSkin 在以下方面做了核心演进：

- **三网外观一体化，登录页同步生效**：在电信外观基础上新增中国联通与中国移动两套完整风格，后台与登录页自动保持一致。
- **无刷新即时预览，保留页面状态**：右上角切换外观时无需重载页面，正在填写的表单、标签页与弹窗状态不会丢失，确认后再保存。
- **原生适配新版 ucode 与双包格式**：面向 OpenWrt / ImmortalWrt 23.05–25.12 的 ucode LuCI，同时提供 IPK（`opkg`）与 APK（`apk`）两种安装包。
- **零常驻进程，卸载自动兜底**：不新增后台服务或监听端口；卸载时若当前仍在使用本主题，会自动回退至其他可用主题，避免后台失联。

## 功能特性

- **三套外观**　页面右上角直接切换，登录页同步使用已保存的外观。
- **无刷新预览**　切换时保留表单输入、标签页与弹窗状态，满意后再保存。
- **完整导航**　按 LuCI 菜单与账号权限生成，兼容 JS 页面和 Lua / CBI 页面。
- **登录验证**　支持 LuCI 登录验证插件提供的验证码等附加字段。
- **响应式布局**　适配桌面与手机，覆盖常见表单、日志和下拉组件。
- **轻量运行**　不新增常驻服务，外观资源按需加载。

## 兼容性

需要基于 **ucode** 的 LuCI（OpenWrt / ImmortalWrt 23.05 及以上），不支持仅提供 Lua 主题模板的旧固件。

| 固件包管理器 | 安装包格式 | Release 文件名格式 | 常见固件 |
| --- | --- | --- | --- |
| `opkg` | IPK | `luci-theme-modemskin_<版本号>_all.ipk` | 23.05、24.10 |
| `apk` | APK | `luci-theme-modemskin-<版本号>.apk` | 25.12、SNAPSHOT |

不确定固件包管理器时，在路由器终端执行以下命令即可查看：

```sh
command -v apk opkg
```

## 安装

1. 前往 [Releases](https://github.com/ohbaby30/luci-theme-modemskin/releases/latest) 下载与固件匹配的 `.ipk` 或 `.apk` 安装包（可同时下载 `SHA256SUMS` 核对完整性）。
2. 将安装包上传到路由器的 `/tmp/` 目录，并确保 `/tmp/` 中仅保留一个 ModemSkin 安装包。
3. （可选）在路由器终端校验 SHA-256，与 `SHA256SUMS` 中对应行比对一致：

   ```sh
   sha256sum /tmp/luci-theme-modemskin*
   ```

4. 按固件包管理器执行对应安装命令：

   **IPK 固件（`opkg`）**

   ```sh
   opkg install /tmp/luci-theme-modemskin_*_all.ipk
   ```

   **APK 固件（`apk`）**

   ```sh
   apk add --allow-untrusted /tmp/luci-theme-modemskin-*.apk
   ```

   <details>
   <summary>也可以直接在路由器终端用 <code>wget</code> 下载到 <code>/tmp/</code></summary>

   从 [Releases](https://github.com/ohbaby30/luci-theme-modemskin/releases/latest) 复制对应安装包的下载链接，在路由器终端执行：

   ```sh
   wget -P /tmp "<Release 安装包下载链接>"
   ```

   下载完成后再执行上方第 3、4 步校验并安装。

   </details>

5. 进入 **系统 → 系统 → 语言和界面**，将主题设为 **ModemSkin**，保存并应用。

更新时上传新安装包并执行同一条安装命令即可，已保存的外观设置会自动保留。

## 使用

| 操作 | 说明 |
| --- | --- |
| 外观 | 在页面右上角选择电信、联通或移动，立即无刷新预览 |
| 保存外观 | 写入配置，刷新页面或重启路由器后仍然生效 |
| 撤销预览 | 恢复到最后一次保存的外观 |
| 快捷入口 | 快速打开各个主菜单 |

保存外观需要相应的写入权限；只读账号仅可预览。

## 常见问题

<details>
<summary><b>更新后页面样式错乱</b></summary>

浏览器可能仍在使用旧缓存，请强制刷新：Windows / Linux 按 `Ctrl + F5`，macOS 按 `Command + Shift + R`。

</details>

<details>
<summary><b>语言和界面中没有 ModemSkin</b></summary>

重新登录 LuCI 后再查看。仍未出现时，请确认固件使用 ucode LuCI，且安装命令没有报错。

</details>

<details>
<summary><b>如何卸载</b></summary>

建议先在 LuCI 中切换到其他主题，再执行对应命令：

```sh
# IPK 固件
opkg remove luci-theme-modemskin

# APK 固件
apk del luci-theme-modemskin
```

若仍在使用 ModemSkin，卸载时会自动切换到其他已安装的主题；没有可用主题时会中止卸载，避免管理界面无法访问。

</details>

## 致谢与许可

电信外观及部分代码、素材源自 [hakureiyuyuko/luci-theme-ctmodem](https://github.com/hakureiyuyuko/luci-theme-ctmodem)，ModemSkin 在此基础上新增联通、移动外观并持续完善。

项目采用 [MIT License](LICENSE)，来源说明见 [NOTICE.md](NOTICE.md)，第三方许可见 [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md)。

品牌名称与标识归各自权利人所有。本项目为独立开发的主题，与上述运营商无关联。
