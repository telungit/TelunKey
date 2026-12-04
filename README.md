<div align="center">

<img src="./images/icon.png" width="112" alt="TelunKey 图标" />

# TelunKey

**macOS 窗口切换 · 键盘与触控板**

按住触发键，一到三个键直达应用与窗口；触控板一滑，把窗口摆好。

[![最新版本](https://img.shields.io/github/v/release/telungit/TelunKey?label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC)](https://github.com/telungit/TelunKey/releases/latest)
![macOS 14+](https://img.shields.io/badge/macOS-14%2B-black?logo=apple)

[telunkey.shop](https://www.telunkey.shop)

[安装](#快速上手) · [反馈](#反馈)

简体中文 | [繁體中文](./README.zh-Hant.md) | [English](./README.en.md) | [日本語](./README.ja.md) | [한국어](./README.ko.md) | [Español](./README.es.md) | [Português](./README.pt.md) | [हिन्दी](./README.hi.md) | [Русский](./README.ru.md) | [Français](./README.fr.md) | [Deutsch](./README.de.md) | [العربية](./README.ar.md)

</div>

## 按键直达

按住触发键（左 / 右 Command、左 / 右 Option 或空格），输入绑定的一到三个键。应用未运行时会打开；只有一个窗口时直接聚焦；有多个窗口时显示选择器。按住触发键期间可查看全部绑定。

<img src="./images/zh/hint.png" width="100%" alt="按住触发键后列出全部绑定的提示菜单" />

## 键位选择器

选择器按键盘布局排列窗口缩略图：1–0、Q–P、A–L、Z–M，每页最多 36 个窗口。按对应的数字或字母键选择。

- 空格：回到最近用过的那个窗口
- 其他桌面的窗口会标出所在桌面
- [ 和 ] 翻页，Esc 取消，也可以直接点

<img src="./images/zh/picker.png" width="100%" alt="窗口选择器" />

## 触发手势

按住触发键，用已启用的单指、双指或三指滑动，将鼠标下的窗口放到半屏、四分之一屏或最大化。

- 上下左右：半屏；四个斜向：四分之一屏
- 不抬手先上再下：最大化，保留菜单栏和 Dock
- 滑进取消区就取消，滑回来还能重选

<p align="center"><img src="./images/zh/gestures.png" width="380" alt="触发手势设置页" /></p>

## 长触选窗与全局手势

三指长触能看到各个桌面和显示器上的窗口。想专心找某个应用？把指针移到它的窗口上，四指长触就只看它的窗口。

滑到目标窗口上松手即可切换，在空白处松手则取消。

三指滑动和往返手势可绑定快捷键或窗口操作。练习模式可预览绑定。

三指先左再右，或先右再左。新安装时，两种往返手势都绑定到 ⌘R，在浏览器里就能刷新页面。

三指滑动或长触与系统手势冲突时，按提示调整三指拖移或滑动设置。返回 TelunKey 后会自动复查；三指点按仍可单独使用。「轻点查询」的冲突会单独提示。

## 把这个窗口移到另一块屏幕

把指针移到要移动的窗口上，用三指按下触控板。窗口轮廓亮起后松手，再点击地图上的目标显示器。按 Esc 可退出。

也可以按住触发键，用已启用的一至三指长触打开地图，滑向目标屏，再抬手确认。窗口会按目标屏的可用区域等比例定位。

- 窗口移入目标显示器当前显示的桌面；全屏窗口或正在显示全屏应用的目标屏不参与
- 确认前可随时滑回；在原屏或空白处抬手、提前松开触发键，或按 Esc 均可取消

## 运行与配置

纯 Swift 编写，没有第三方依赖，常驻菜单栏。配置保存在本机，可导入导出；界面支持 12 种语言。

https://github.com/user-attachments/assets/bf6afeee-3813-410c-87db-9696f364cea7

## 快速上手

需要 macOS 14 及以上，并已安装 [Homebrew](https://brew.sh/)：

```bash
brew install --cask telungit/tap/telunkey
```

首次打开会有向导，带你完成权限、触发键、快捷键和手势设置。

在初次设置的第三步，或从菜单栏面板顶栏打开「动作工坊」。选中一个常用应用，输入一到三个键，例如给浏览器绑定 B。按住触发键再按 B 就能试用。免费版可绑定最多 5 个不同应用。

之后可在应用内更新，或执行：

```bash
brew upgrade --cask --greedy telungit/tap/telunkey
```

## 权限

| 权限 | 用途 |
| --- | --- |
| 辅助功能（必需） | 监听触发键与手势，切换、调整窗口 |
| 屏幕录制（可选） | 生成窗口缩略图；未授予时显示应用图标，切换不受影响 |

## 反馈

- [GitHub Issues](https://github.com/telungit/TelunKey/issues)
- [Telegram](https://t.me/telungram)
