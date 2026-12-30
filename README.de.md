# DataballPro

Eine Desktop-App für die Videoanalyse im Fußball: Spiele annotieren, auf Clips zeichnen und mit
Tracking-Daten arbeiten.

[![Neueste Version](https://img.shields.io/github/v/release/ouyang1030/DataballPro)](https://github.com/ouyang1030/DataballPro/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/ouyang1030/DataballPro/total)](https://github.com/ouyang1030/DataballPro/releases)
[![Hilfe](https://img.shields.io/badge/docs-Help%20Center-blue)](https://ouyang1030.github.io/DataballPro/de/)

[English](README.md) | [简体中文](README.zh-CN.md) | **Deutsch**

![Spielvideo und 2D-Spielfeld nebeneinander, darunter die Zeitleiste; das Spielbild ist unkenntlich gemacht](pics/main_dashboard.png)

## Download

Lade die Datei für dein System von der
[neuesten Version](https://github.com/ouyang1030/DataballPro/releases/latest) herunter.

| System  | Datei                                              | Voraussetzung                                          |
| ------- | -------------------------------------------------- | ------------------------------------------------------ |
| macOS   | `aarch64.dmg`                                      | macOS ab 13 und Apple Silicon. Keine Intel-Macs        |
| Windows | `x64-setup.exe`, oder `.msi` für verwaltete Geräte | Windows 10 oder 11, x64                                |
| Linux   | `amd64.AppImage`                                   | x86_64 und glibc 2.38 oder neuer, etwa in Ubuntu 24.04 |

FFmpeg ist enthalten. Nur für Aufnahmen von YouTube brauchst du ein weiteres Programm,
[yt-dlp](https://github.com/yt-dlp/yt-dlp).

## Erster Start

Die Installationsdateien sind noch nicht signiert, dein System warnt dich deshalb vielleicht.

**macOS** meldet, die App sei beschädigt. Führe das im Terminal aus und öffne die App erneut:

```bash
xattr -cr /Applications/DataballPro.app
```

**Windows** zeigt eine Warnung von SmartScreen. Klicke auf **Weitere Informationen**, dann auf
**Trotzdem ausführen**.

**Linux** braucht eine ausführbare Datei. Startet sie nicht, installiere FUSE 2 (`libfuse2t64`
unter Ubuntu 24.04).

```bash
chmod +x DataballPro_*_amd64.AppImage
./DataballPro_*_amd64.AppImage
```

## Was du damit machen kannst

- **Annotieren**: ein Spielvideo, oder einen Livestream während der Aufnahme, mit eigenen
  Schaltflächen und Tasten. Auf der Zeitleiste korrigierst und filterst du die Annotationen und
  siehst sie wieder an.
- **Zeichnen**: Pfeile, Halos, Zonen, Namensschilder und mehr auf Clips. Zeichnungen können
  Spielern folgen oder das Video bei einem Bild anhalten. Das Ergebnis exportierst du als MP4.
- **Tracking-Daten**: aus TRACAB mit Opta F24/F7, TGV mit Match XML, FIFA EFI oder CSV, synchron
  zum Video auf einem 2D-Spielfeld, mit Voronoi-Diagrammen, konvexen Hüllen, Formationen und
  Deckung.
- **Auswerten**: Pässe, Übergänge, Laufwerte und Positionen, Vergleiche von Zeiträumen und
  Spielern und die Übereinstimmung zwischen Codierern (Cohens und Fleiss' κ).
- **Exportieren**: Annotationen, Ereignisse und Tracking-Daten als CSV oder JSON, ausgewählte
  Clips als eine MP4.

Die App gibt es auf Deutsch, Englisch, Chinesisch, Spanisch, Französisch, Japanisch, Koreanisch
und Arabisch.

## Hilfe

Das [Help Center](https://ouyang1030.github.io/DataballPro/de/) gibt es auf Deutsch, Englisch und
Chinesisch. Beginne mit
[Erste Schritte](https://ouyang1030.github.io/DataballPro/de/fundamentals/getting-started/).

## Updates

Wähle unter macOS und Windows in der App **Nach Updates suchen...**. Unter Linux ersetze das
AppImage durch das neueste.

## Deine Daten

Ein Projekt ist ein Ordner auf deinem Computer. Die App lädt nichts hoch, und auch die
Spielererkennung läuft auf deinem Computer. Ins Netz geht sie nur, wenn du nach Updates suchst,
und für die Streams und Webseiten, die du eingibst.

## Ein Problem melden

Eröffne ein [Issue](https://github.com/ouyang1030/DataballPro/issues) mit deinem System, der
Version der App, was du getan hast und was passiert ist. Die Logdateien helfen dabei:

- macOS: `~/Library/Logs/com.databallpro.app/`
- Windows: `%LOCALAPPDATA%\com.databallpro.app\logs\`
- Linux: `~/.local/share/com.databallpro.app/logs/`

Sie können Dateinamen und Pfade enthalten. Sieh sie durch, bevor du sie anhängst.

## Lizenz

[PolyForm Noncommercial License 1.0.0](LICENSE): kostenlos für Forschung, Lehre, private Projekte
und andere nichtkommerzielle Zwecke. Für kommerzielle Nutzung brauchst du eine eigene Lizenz.
Eröffne dafür ein Issue.
