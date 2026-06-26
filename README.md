# ExifSort Pro — Releases

[**日本語**](#日本語) | [**English**](#english)

> このリポジトリは **配布専用** です。ExifSort Pro の macOS / Windows 用バイナリのみが置かれます。**ソースコードは別の非公開リポジトリで開発されています**。

> This is a **distribution-only** repository for ExifSort Pro macOS / Windows binaries. **The source code is developed in a separate private repository.**

---

## 日本語

### ExifSort Pro とは

撮影日時・機種・場所などのメタデータをもとに、写真・動画を自動でフォルダ分けする macOS / Windows アプリ。

- 公式サイト: [https://exifsort.web.app/](https://exifsort.web.app/)
- 元ファイルは **コピーのみ・無破壊**、いつでも巻き戻し可能
- 買い切り、サブスクなし
- 完全オフライン、外部送信ゼロ

### ダウンロード

[**最新版を入手 → Releases ページ**](https://github.com/satoshi0207/ExifSortPro/releases/latest)

| OS | ファイル |
|---|---|
| macOS 12 (Monterey) 以降 (Apple Silicon) | `ExifSort-Pro-macOS.dmg` |
| Windows 10 / 11 (64-bit) | `ExifSort-Pro-Windows.zip` |

### インストール

#### macOS
1. `.dmg` をダブルクリック
2. アイコンを「Applications」フォルダにドラッグ
3. 初回起動: Finder で **右クリック → 開く** をクリック (未署名のため)
4. 「ディスクイメージから起動しています」と出たら、Applications フォルダから起動

#### Windows
1. `.zip` をダウンロード → 右クリック → 「すべて展開」
2. 展開したフォルダ内の `ExifSort Pro.exe` をダブルクリック
3. SmartScreen 警告が出たら **「詳細情報」→「実行」**

詳しい使い方は [USER_GUIDE](https://exifsort.web.app/) (近日公開予定) を参照。

### 不具合報告 / フィードバック

このリポジトリの [Issues](https://github.com/satoshi0207/ExifSortPro/issues/new) からどうぞ。
β 版なので、どんな小さな違和感でも歓迎します。

### ライセンス

MIT License — [`LICENSE`](LICENSE) 参照。
同梱の ExifTool (Phil Harvey 作) は Artistic / GPL デュアルライセンスで配布されています。

---

## English

### What is ExifSort Pro

A macOS / Windows app that auto-sorts your photos and videos into folders using their EXIF metadata (capture date, camera model, location, etc.).

- Website: [https://exifsort.web.app/](https://exifsort.web.app/)
- **Copy-only · originals never modified**, fully rewindable
- One-time purchase, no subscription
- Fully offline, zero telemetry

### Download

[**Get the latest version → Releases page**](https://github.com/satoshi0207/ExifSortPro/releases/latest)

| OS | File |
|---|---|
| macOS 12 (Monterey) or later (Apple Silicon) | `ExifSort-Pro-macOS.dmg` |
| Windows 10 / 11 (64-bit) | `ExifSort-Pro-Windows.zip` |

### Install

#### macOS
1. Double-click the `.dmg`
2. Drag the icon into the **Applications** folder
3. On first launch: **right-click → Open** in Finder (the build is unsigned)
4. If "launched from a disk image" warns, launch from the Applications folder instead

#### Windows
1. Download the `.zip`, right-click and **Extract All**
2. Double-click `ExifSort Pro.exe` inside the extracted folder
3. If SmartScreen warns, click **More info → Run anyway**

See the [USER_GUIDE](https://exifsort.web.app/) (coming soon) for full usage.

### Feedback

Please file bugs or suggestions in [this repo's Issues](https://github.com/satoshi0207/ExifSortPro/issues/new).
This is a beta release — even small bits of friction are welcome reports.

### License

MIT License — see [`LICENSE`](LICENSE).
The bundled ExifTool (by Phil Harvey) is distributed under the Artistic / GPL dual license.
