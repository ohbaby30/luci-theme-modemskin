<div align="center">

# ModemSkin

**为 OpenWrt / ImmortalWrt 打造的运营商光猫风格 LuCI 主题**

一个主题，电信、联通、移动三套外观，在线切换，即时预览。

[![Release](https://img.shields.io/github/v/release/ohbaby30/luci-theme-modemskin?label=Release&color=2E8FC0)](https://github.com/ohbaby30/luci-theme-modemskin/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/ohbaby30/luci-theme-modemskin/total?label=Downloads&color=F08030)](https://github.com/ohbaby30/luci-theme-modemskin/releases)
[![License](https://img.shields.io/github/license/ohbaby30/luci-theme-modemskin?label=License&color=5CB6C9)](LICENSE)

[界面预览](#界面预览) · [功能特性](#功能特性) · [安装](#安装) · [使用](#使用) · [常见问题](#常见问题) · [从源码构建](#从源码构建)

</div>

## 界面预览

| 中国电信 | 中国联通 | 中国移动 |
| :---: | :---: | :---: |
| ![电信外观主界面](docs/images/telecom.jpg) | ![联通外观主界面](docs/images/unicom.jpg) | ![移动外观主界面](docs/images/mobile.jpg) |
| ![电信外观登录页](docs/images/telecom-login.jpg) | ![联通外观登录页](docs/images/unicom-login.jpg) | ![移动外观登录页](docs/images/mobile-login.jpg) |

<div align="center"><sub>点击图片可查看大图。界面由主题实际模板与样式生成，设备信息为示例数据。</sub></div>

## 功能特性

- **三套外观**　页面右上角直接切换，登录页同步使用已保存的外观。
- **无刷新预览**　切换时保留表单输入、标签页与弹窗状态，满意后再保存。
- **完整导航**　按 LuCI 菜单与账号权限生成，兼容 JS 页面和 Lua / CBI 页面。
- **登录验证**　支持 LuCI 登录验证插件提供的验证码等附加字段。
- **响应式布局**　适配桌面与手机，覆盖常见表单、日志和下拉组件。
- **轻量运行**　不新增常驻服务，外观资源按需加载。

## 兼容性

需要基于 **ucode** 的 LuCI（OpenWrt / ImmortalWrt 23.05 及以上），不支持仅提供 Lua 主题模板的旧固件。

| 固件包管理器 | 安装包格式 | 常见固件 |
| --- | --- | --- |
| `opkg` | IPK | 23.05、24.10 |
| `apk` | APK | 25.12、SNAPSHOT |

不确定时，在路由器上执行 `command -v apk opkg` 查看。

## 安装

1. 从 [Releases](https://github.com/ohbaby30/luci-theme-modemskin/releases/latest) 下载对应格式的安装包，可用 `SHA256SUMS` 校验完整性。
2. 将安装包上传到路由器的 `/tmp/`，并确保该目录中只有一个 ModemSkin 安装包。
3. 执行安装命令：

   **IPK 固件**

   ```sh
   opkg install /tmp/luci-theme-modemskin_*_all.ipk
   ```

   **APK 固件**

   ```sh
   apk add --allow-untrusted /tmp/luci-theme-modemskin-*.apk
   ```

4. 进入 **系统 → 系统 → 语言和界面**，将主题设为 **ModemSkin**，保存并应用。

更新时上传新安装包并执行同一条命令，已保存的外观会保留。

## 使用

| 操作 | 说明 |
| --- | --- |
| 外观 | 选择电信、联通或移动，立即预览 |
| 保存外观 | 写入配置，刷新页面或重启后仍然生效 |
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

## 从源码构建

需要 Docker、Node.js 22 和 `curl`。输出目录必须是源码目录之外的绝对路径：

```sh
git clone https://github.com/ohbaby30/luci-theme-modemskin.git
cd luci-theme-modemskin
sh scripts/build-in-docker.sh "$(dirname "$PWD")/modemskin-build" both
```

最后一个参数可选 `apk`、`ipk` 或 `both`。

使用 OpenWrt SDK 或完整源码编译时，请将整个仓库克隆到源码树的 `package/` 目录，并先安装 `luci` feed。

## 致谢与许可

电信外观及部分代码、素材源自 [hakureiyuyuko/luci-theme-ctmodem](https://github.com/hakureiyuyuko/luci-theme-ctmodem)，ModemSkin 在此基础上新增联通、移动外观并持续完善。

项目采用 [MIT License](LICENSE)，来源说明见 [NOTICE.md](NOTICE.md)，第三方许可见 [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md)。

品牌名称与标识归各自权利人所有。本项目为独立开发的主题，与上述运营商无关联。
