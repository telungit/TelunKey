<div align="center">

[简体中文](./README.md) | [繁體中文](./README.zh-Hant.md) | [English](./README.en.md) | 日本語 | [한국어](./README.ko.md) | [Español](./README.es.md) | [Português](./README.pt.md) | [हिन्दी](./README.hi.md) | [Русский](./README.ru.md) | [Français](./README.fr.md) | [Deutsch](./README.de.md) | [العربية](./README.ar.md)

<img src="./images/icon.png" width="72" alt="TelunKey アイコン" />

# TelunKey

macOS のウインドウ切り替え · キーボードとトラックパッド

[デモを試す](https://www.telunkey.shop/ja#demo) · [問題を報告](https://github.com/telungit/TelunKey/issues)

</div>

## 機能デモ

- **[キーで切り替え](https://www.telunkey.shop/ja#demo)** — トリガーキーを押したまま1〜3文字を順に入力すると、アプリやウインドウへすぐに切り替えられます。
- **[長押しで選択](https://www.telunkey.shop/ja#feature-global)** — 3本指の長押しでアプリバーを表示し、左右でアプリ、上下でウインドウを選んで指を離すと切り替えや起動ができます。
- **[画面間の移動](https://www.telunkey.shop/ja#feature-display)** — ウインドウにポインタを合わせて3本指でクリック。指を離して移動先の画面をクリックします。

## インストール

macOS 14 以降に対応しています。[Homebrew](https://brew.sh/) でインストールします。

```bash
brew install --cask telungit/tap/telunkey && open -a TelunKey
```

## ウインドウを切り替えてみる

TelunKey のメニューバーパネルから「アクション工房」を開き、Finder を選んで `F` を割り当てます。アプリごとに1〜3個のキーを設定できます。

トリガーキーを押しながら `F` を押します。Finder のウインドウが複数ある場合は、目的のサムネイルに表示されたキーを押します。

## 画面と動画

https://github.com/user-attachments/assets/bf6afeee-3813-410c-87db-9696f364cea7

<img src="./images/en/hint.png" width="100%" alt="トリガーキーを押している間に割り当てを一覧表示するヒントメニュー" />

![各ウインドウの選択キーが表示された Finder のサムネイル](./images/en/picker.png)

<p align="center"><img src="./images/en/gestures.png" width="380" alt="トリガージェスチャ設定" /></p>
