<div align="center">

<img src="./images/icon.png" width="112" alt="TelunKey icon" />

# TelunKey

**Window switching for macOS · Keys and trackpad**

Hold a trigger key and type one to three keys to reach any app or window. Swipe the trackpad to put it in place.

[![Latest release](https://img.shields.io/github/v/release/telungit/TelunKey?label=release)](https://github.com/telungit/TelunKey/releases/latest)
![macOS 14+](https://img.shields.io/badge/macOS-14%2B-black?logo=apple)

[telunkey.shop](https://www.telunkey.shop)

[Install](#install) · [Feedback](#feedback)

[简体中文](./README.md) | [繁體中文](./README.zh-Hant.md) | English | [日本語](./README.ja.md) | [한국어](./README.ko.md) | [Español](./README.es.md) | [Português](./README.pt.md) | [हिन्दी](./README.hi.md) | [Русский](./README.ru.md) | [Français](./README.fr.md) | [Deutsch](./README.de.md) | [العربية](./README.ar.md)

</div>

## Direct keys

Hold a trigger key (left / right Command, left / right Option, or Space) and enter the one to three keys assigned to an app. If the app is not running, it opens; if it has one window, that window gets focus; if it has several, the selector appears. Hold the trigger key to view all bindings.

<img src="./images/en/hint.png" width="100%" alt="Hint menu listing all bindings while the trigger key is held" />

## Keyboard selector

The selector arranges window thumbnails in keyboard order: 1–0, Q–P, A–L, Z–M, with up to 36 windows per page. Press the corresponding number or letter to select a window.

- Space: back to the window you used last
- Windows on other desktops show which desktop they are on
- [ and ] change pages, Esc cancels, or just click

<img src="./images/en/picker.png" width="100%" alt="Window selector" />

## Trigger gestures

Hold the trigger key and swipe with your enabled one-, two-, or three-finger gesture to arrange the window under the pointer in halves, quarters, or maximized.

- Up, down, left, right: halves. Four diagonals: quarters
- Up then down without lifting: maximize, keeping the menu bar and Dock
- Slide into the cancel zone to cancel, slide back to choose again

<p align="center"><img src="./images/en/gestures.png" width="380" alt="Trigger gesture settings" /></p>

## Window selection and global gestures

Rest three fingers on the trackpad to see windows across desktops and displays. Looking for one app? Point at one of its windows and rest four fingers to narrow the list.

Slide to a window and lift to switch. Lift over empty space to cancel.

Assign shortcuts or window actions to three-finger swipes and return strokes. Use practice mode to preview a binding.

Slide three fingers left then right, or right then left. On a fresh install both gestures send ⌘R to refresh a browser page.

If macOS uses a three-finger swipe or drag, follow the settings link to resolve the conflict. TelunKey checks again when you return. Taps and clicks remain available. Conflicts with tap to Look Up are reported separately.

## Send this window to another display

Point at the window and physically click the trackpad with three fingers. Its outline lights up. Release, then click the destination display on the map. Esc cancels.

You can also hold the trigger key and rest one, two or three fingers on the trackpad, depending on your settings. Slide to the target display and lift to confirm. The window keeps its relative position in the available space.

- Moves the window to the desktop currently visible on the target display; full-screen windows and displays showing a full-screen app are excluded
- Slide back anytime before confirming; lift on the source display or empty space, release the trigger key early, or press Esc to cancel

## Runtime and settings

Written in pure Swift with no third-party dependencies, living in the menu bar. Settings stay on your Mac and can be imported or exported; the interface is available in 12 languages.

https://github.com/user-attachments/assets/bf6afeee-3813-410c-87db-9696f364cea7

<a id="install"></a>

## Get started

Requires macOS 14 or later and [Homebrew](https://brew.sh/):

```bash
brew install --cask telungit/tap/telunkey
```

On first launch, a setup guide walks you through permissions, trigger keys, shortcuts, and gestures.

Open Action Studio in step three of setup or from the top of the menu bar panel. Select an app and type one to three keys. For example, assign B to your browser, then hold the trigger key and press B to try it. The free edition supports up to five distinct apps.

Update from within the app, or run:

```bash
brew upgrade --cask --greedy telungit/tap/telunkey
```

## Permissions

| Permission | Used for |
| --- | --- |
| Accessibility (required) | Detecting trigger keys and gestures; switching and arranging windows |
| Screen Recording (optional) | Window thumbnails; without it, app icons are shown and switching still works |

<a id="feedback"></a>

## Feedback

- [GitHub Issues](https://github.com/telungit/TelunKey/issues)
- [Telegram](https://t.me/telungram)
