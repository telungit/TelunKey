<div align="center">

<img src="./images/icon.png" width="112" alt="TelunKey-Symbol" />

# TelunKey

**Fensterwechsel für macOS · Tastatur und Trackpad**

Auslösetaste halten und ein bis drei Tasten tippen, um jede App und jedes Fenster zu erreichen. Mit einer Wischgeste auf dem Trackpad platzieren.

[![Neueste Version](https://img.shields.io/github/v/release/telungit/TelunKey?label=release)](https://github.com/telungit/TelunKey/releases/latest)
![macOS 14+](https://img.shields.io/badge/macOS-14%2B-black?logo=apple)

[telunkey.shop](https://www.telunkey.shop)

[Installation](#install) · [Feedback](#feedback)

[简体中文](./README.md) | [繁體中文](./README.zh-Hant.md) | [English](./README.en.md) | [日本語](./README.ja.md) | [한국어](./README.ko.md) | [Español](./README.es.md) | [Português](./README.pt.md) | [हिन्दी](./README.hi.md) | [Русский](./README.ru.md) | [Français](./README.fr.md) | Deutsch | [العربية](./README.ar.md)

</div>

## Direkte Tasten

Halte eine Auslösetaste (linke / rechte Befehlstaste, linke / rechte Wahltaste oder Leertaste) und drücke die ein bis drei Tasten, die einer App zugewiesen sind. Läuft die App nicht, wird sie geöffnet; ein Fenster kommt nach vorn; bei mehreren erscheint die Auswahl. Solange die Auslösetaste gehalten wird, sind alle Zuweisungen sichtbar.

<img src="./images/en/hint.png" width="100%" alt="Hinweismenü mit allen Zuweisungen bei gehaltener Auslösetaste" />

## Tastatur-Auswahl

Die Auswahl ordnet Fensterminiaturen wie die Tastatur an: 1–0, Q–P, A–L, Z–M, mit bis zu 36 Fenstern pro Seite. Die entsprechende Ziffer oder der Buchstabe wählt ein Fenster aus.

- Leertaste: zurück zum zuletzt genutzten Fenster
- Fenster auf anderen Schreibtischen zeigen ihren Schreibtisch
- [ und ] blättern, Esc bricht ab – oder einfach klicken

<img src="./images/en/picker.png" width="100%" alt="Fensterauswahl" />

## Auslösegesten

Halte die Auslösetaste und wische mit den aktivierten ein, zwei oder drei Fingern, um das Fenster unter dem Zeiger halb, geviertelt oder maximiert anzuordnen.

- Hoch, runter, links, rechts: Hälften. Vier Diagonalen: Viertel
- Hoch und wieder runter ohne abzusetzen: maximieren, Menüleiste und Dock bleiben
- In die Abbruchzone wischen bricht ab, zurückwischen wählt neu

<p align="center"><img src="./images/en/gestures.png" width="380" alt="Einstellungen für Auslösegesten" /></p>

## Fensterauswahl und globale Gesten

Legen Sie drei Finger auf das Trackpad, um Fenster auf allen Schreibtischen und Displays zu sehen. Für die Fenster einer einzelnen App zeigen Sie auf eines davon und legen vier Finger auf.

Gleiten Sie zu einem Fenster und heben Sie die Finger an, um zu wechseln. Über einer freien Fläche wird die Auswahl abgebrochen.

Dreifinger-Wischgesten und Richtungswechsel lassen sich mit Tastenkürzeln oder Fensteraktionen belegen. Im Übungsmodus können Sie die Belegung ausprobieren.

Streichen Sie mit drei Fingern nach links und zurück oder nach rechts und zurück. Nach einer Neuinstallation senden beide Gesten ⌘R und laden die Browserseite neu.

Belegt macOS eine Wisch- oder Ziehgeste mit drei Fingern, folgen Sie dem Link zu den Systemeinstellungen. TelunKey prüft beim Zurückkehren erneut. Tippen und Klicken bleiben verfügbar. Konflikte mit dem Tippen zum Nachschlagen werden separat angezeigt.

## Verschieben Sie das Fenster auf ein anderes Display

Zeigen Sie auf das Fenster und drücken Sie das Trackpad mit drei Fingern. Sobald der Fensterrahmen aufleuchtet, lassen Sie los und klicken in der Übersicht auf das Zieldisplay. Esc bricht den Vorgang ab.

Alternativ halten Sie die Auslösetaste und legen je nach Einstellung einen, zwei oder drei Finger auf das Trackpad. Gleiten Sie zum Zieldisplay und heben Sie die Finger zum Bestätigen an. Das Fenster behält seine relative Position in der verfügbaren Arbeitsfläche.

- Verschiebt das Fenster auf den aktuell sichtbaren Schreibtisch des Zieldisplays; Vollbildfenster und Displays mit einer Vollbild-App sind ausgeschlossen
- Vor dem Bestätigen jederzeit zurückgleiten; Anheben auf dem Quelldisplay oder im Leerraum, vorzeitiges Loslassen der Auslösetaste oder Esc bricht ab

## Betrieb und Einstellungen

TelunKey ist in Swift geschrieben, hat keine Abhängigkeiten von Drittanbietern und läuft in der Menüleiste. Einstellungen bleiben auf deinem Mac und lassen sich importieren und exportieren; die Oberfläche gibt es in 12 Sprachen.

https://github.com/user-attachments/assets/bf6afeee-3813-410c-87db-9696f364cea7

<a id="install"></a>

## Loslegen

Benötigt macOS 14 oder neuer sowie [Homebrew](https://brew.sh/):

```bash
brew install --cask telungit/tap/telunkey
```

Beim ersten Start führt dich ein Einrichtungsassistent durch Berechtigungen, Auslösetasten, Kürzel und Gesten.

Öffnen Sie das Aktions-Studio im dritten Einrichtungsschritt oder oben im Menüleistenfenster. Wählen Sie eine App und tippen Sie eine bis drei Tasten. Weisen Sie etwa dem Browser B zu und testen Sie die Belegung, indem Sie die Auslösetaste halten und B drücken. Die kostenlose Version unterstützt bis zu fünf verschiedene Apps.

Aktualisieren kannst du direkt in der App oder mit:

```bash
brew upgrade --cask --greedy telungit/tap/telunkey
```

## Berechtigungen

| Berechtigung | Wofür |
| --- | --- |
| Bedienungshilfen (erforderlich) | Auslösetasten und Gesten erkennen; Fenster wechseln und anordnen |
| Bildschirmaufnahme (optional) | Fenster-Miniaturen; ohne sie werden App-Symbole angezeigt, das Wechseln funktioniert weiterhin |

<a id="feedback"></a>

## Feedback

- [GitHub Issues](https://github.com/telungit/TelunKey/issues)
- [Telegram](https://t.me/telungram)
