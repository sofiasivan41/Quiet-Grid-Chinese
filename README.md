# Quiet Grid 简体中文版 | Simplified Chinese Edition

> **非官方汉化项目 / Unofficial localization**
>
> 基于 [lendl/quiet-grid](https://github.com/lendl/quiet-grid)。感谢原作者及所有开源贡献者。本项目与原作者无官方隶属关系。

## 中文版说明

- 基础应用版本：1.18.0；当前汉化面向 Android。
- 主要修改：简体中文界面、游戏说明及语言适配；独立应用包名 `com.quietgrid.chinese`；APK 自动构建流程。
- 目标是保留原版玩法，而非重新开发游戏。英文单词类谜题不保证已转换为中文词库。
- 已在 Redmi K70（Android 15）安装并打开中文界面；尚未完成全部游戏测试。
- 文档更新日期：2026-12-21。

## 下载与安装

前往 [Actions](https://github.com/sofiasivan41/Quiet-Grid-Chinese/actions/workflows/chinese-apk.yml)，选择成功的 Build Chinese APK 任务，下载 Artifacts 中的 Quiet-Grid-Chinese-APK，解压后安装 APK。下载可能需要登录 GitHub，构建产物有保留期限。

目前提供 Debug 构建，尚未建立固定发布签名；后续版本可能无法直接覆盖安装。原版与中文版使用不同包名，游戏记录不会自动迁移。

## 反馈与许可

欢迎通过 [Issues](https://github.com/sofiasivan41/Quiet-Grid-Chinese/issues) 反馈翻译问题。项目沿用 [GPL-3.0](LICENSE)，保留原项目版权与许可声明。原版功能问题可参考上游项目。

## English notice

This is an unofficial Android Simplified Chinese localization of Quiet Grid by [lendl](https://github.com/lendl/quiet-grid). Changes focus on localization, a separate Android application ID and an APK build workflow. It is not endorsed by the upstream developer. The project remains licensed under GPL-3.0. Full gameplay and translation coverage have not yet been verified.

---

## 原版项目介绍 / Upstream project information

以下保留原项目 README 作为参考。下方商店链接、版本徽章、截图和签名指纹均属于**原版**，不是本汉化 APK 的下载入口或签名。

<p align="center"><img src="assets/banner.png" alt="Quiet Grid" width="100%"></p>

<p align="center"><b>Calm logic and word puzzles for Android, iPhone and iPad. No ads, no account, no internet.</b></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0-blue.svg" alt="License: GPL-3.0"></a>
  <a href="https://f-droid.org/en/packages/com.quietgrid.app/"><img src="https://img.shields.io/f-droid/v/com.quietgrid.app" alt="F-Droid version"></a>
  <a href="https://apps.apple.com/app/id6838225931"><img src="https://img.shields.io/itunes/v/6838225931" alt="App Store version"></a>
  <a href="https://github.com/lendl/quiet-grid/releases/latest"><img src="https://img.shields.io/github/v/release/lendl/quiet-grid" alt="GitHub release"></a>
  <a href="https://github.com/lendl/quiet-grid/releases"><img src="https://img.shields.io/github/downloads/lendl/quiet-grid/total" alt="GitHub downloads"></a>
  <img src="https://img.shields.io/badge/no%20ads%20%C2%B7%20no%20tracking-brightgreen" alt="No ads, no tracking">
</p>

<p align="center">
  <a href="https://f-droid.org/en/packages/com.quietgrid.app/">
    <img src="https://f-droid.org/badge/get-it-on.png" alt="Get it on F-Droid" height="60">
  </a>
  <a href="https://play.google.com/store/apps/details?id=com.quietgrid.app">
    <img src="https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png" alt="Get it on Google Play" height="60">
  </a>
  <a href="https://apps.apple.com/app/id6838225931">
    <img src="assets/app-store-badge.svg" alt="Download on the App Store" height="60">
  </a>
</p>

<p align="center">Android APK also on <a href="https://github.com/lendl/quiet-grid/releases/latest">GitHub Releases</a> · <a href="https://apkpure.com/p/com.quietgrid.app">APKPure</a></p>

<p align="center">
  <img src="assets/phone/01.png" alt="Daily puzzle screenshot" width="200">
  <img src="assets/phone/02.png" alt="Games list screenshot" width="200">
  <img src="assets/phone/03.png" alt="Sudoku mid-solve screenshot" width="200">
  <img src="assets/phone/04.png" alt="Difficulty picker screenshot" width="200">
</p>

<p align="center"><a href="#features">Features</a> · <a href="#privacy">Privacy</a> · <a href="#download">Download</a> · <a href="docs/DEVELOPMENT.md">Development</a></p>

## Features

### Logic

- **Sudoku** — Place digits 1 through 9 so every row, column, and box stays valid.
- **Killer Sudoku** — Sudoku with no givens, only cage sums to guide you.
- **Mini Sudoku** — Small Sudoku grids: 4×4 to warm up, 6×6 when you want more.
- **Takuzu** — Fill grid with 0s and 1s using logic.
- **Nonogram** — Fill cells to match the row and column clues.
- **Minesweeper** — Clear grid without opening mine.
- **Hex Minesweeper** — Six sides, same mines.
- **Animal Doku** — Place one animal per row, column, and colored region.
- **Star Battle** — Place your stars, keep them apart.
- **Links** — Join every pair of dots and fill the grid.
- **Circuit** — Turn the tiles until every wire is live.
- **Hashi** — Bridge the islands into one network.

### Word

- **Word Search** — Trace listed words in straight lines and solve the hidden bonus word from the grid.
- **Word Guess** — Guess the hidden word in six tries.
- **Guess by Numbers** — Crack the hidden word using only two numbers.
- **Theme Clear** — Clear the grid with words from one theme.
- **Word Swap** — Swap letter tiles until every line spells a word.

### Memory

- **Chimp Test** — Tap the numbers in order before they disappear.
- **Sequence Memory** — Watch the pads light up, then repeat the sequence.
- **Matching Pairs** — Flip two cards at a time and find every pair.

### Spatial

- **2048** — Merge tiles to reach 2048.
- **Block Fill** — Drag pieces onto the board and clear full lines. Includes an Endless mode.
- **Arrow Escape** — Clear the board, one arrow at a time.
- **Block Escape** — Slide the blocks aside and set the coral block free.

In beta on Android only, enable in Settings: N-Back, Who Did It?.

### Also

- Daily puzzle with reminders; puzzle mixes; four difficulty levels
- Home-screen widgets (Android only)
- Seven themes incl. colorblind-friendly Pencil; optional timer
- Languages: English, Dutch, German, French, Spanish, Portuguese, Polish, Italian

## Privacy

> Quiet Grid makes no network requests. No analytics, no crash reporting, no accounts. Everything — puzzle progress, stats, and settings — stays on your device. See [PRIVACY.md](PRIVACY.md).
>
> - **Android:** the app has no INTERNET permission. The only permissions it requests are `POST_NOTIFICATIONS` (for optional daily puzzle reminders) and `VIBRATE` (for haptic feedback).
> - **iPhone and iPad:** the only permission it asks for is notifications, for the same optional reminders. The App Store privacy label is "Data Not Collected".

## Download

| Source | Link |
| --- | --- |
| F-Droid | <https://f-droid.org/en/packages/com.quietgrid.app/> |
| Google Play | <https://play.google.com/store/apps/details?id=com.quietgrid.app> |
| App Store (iPhone, iPad) | <https://apps.apple.com/app/id6838225931> |
| GitHub Releases (Android APK) | <https://github.com/lendl/quiet-grid/releases/latest> |
| APKPure (Android APK) | <https://apkpure.com/p/com.quietgrid.app> |

### Signing certificate

The APK on GitHub Releases is signed with this certificate. Apps like Obtainium can check it (SHA-256):

```text
FC:1C:D9:2A:FA:47:C3:C1:9D:E3:CA:86:55:E9:31:D7:98:EC:C0:DB:20:32:8D:08:24:B6:72:27:0D:02:01:EF
```

F-Droid builds the app itself and signs it with its own key, and Google Play uses Google's app signing key, so copies from those stores show a different certificate.

## Development

Built natively with Kotlin and Jetpack Compose. See [`docs/DEVELOPMENT.md`](docs/DEVELOPMENT.md) for build setup and puzzle generation.

## Contributing

Bug reports, puzzle feedback, translations and ideas are all welcome. Questions and new game ideas go in [Discussions](https://github.com/lendl/quiet-grid/discussions); see [CONTRIBUTING.md](CONTRIBUTING.md) before sending code.

## License

[GNU General Public License v3.0](LICENSE)
