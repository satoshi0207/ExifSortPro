# ExifSortPro — Releases

[**日本語**](#日本語) | [**English**](#english)

> このリポジトリは **配布専用** です。ExifSortPro の macOS 用バイナリのみが置かれます。**ソースコードは別の非公開リポジトリで開発されています**。

> This is a **distribution-only** repository for ExifSortPro macOS binaries. **The source code is developed in a separate private repository.**

---

## 日本語

### ExifSortPro とは

撮影日時・機種・レンズなどのメタデータをもとに、写真・動画を自動でフォルダ分けする macOS アプリ。

- 公式サイト: [https://exifsort.web.app/](https://exifsort.web.app/)
- 元ファイルは **コピーのみ・無破壊**。移動もリネームもせず、いつでも巻き戻せます
- 買い切り（予定）、サブスクなし
- 完全オフライン、外部送信ゼロ

### いまはベータテスト中です

一般公開ではなく、**招待制**で少人数のテスターに使っていただいている段階です。
参加のお申し込みは [https://exifsort.web.app/details/#beta](https://exifsort.web.app/details/#beta) からどうぞ。

### 動作環境

| | |
|---|---|
| macOS | **12 Monterey 以降** |
| CPU | **Apple Silicon・Intel 両対応**（universal2 の1本） |
| ファイル | `ExifSortPro-0.1.0-beta1.dmg`（約 77 MB） |

⚠️ **Intel Mac をお持ちの方へ。** 実機での起動確認ができていません。
**動いた／動かなかった、どちらでもご一報いただけると助かります。**

### インストール

1. `.dmg` をダブルクリック
2. アイコンを **Applications** フォルダにドラッグ
3. Applications フォルダから起動

Developer ID 署名 + Apple 公証済みで、`.app` 側にも公証チケットを貼ってあります。
**ダブルクリックでそのまま起動でき、Gatekeeper の警告は出ません。**
インターネットに繋がっていない状態でも初回から起動できます。

「ExifSortPro はディスクイメージから起動しています」と出たときは、DMG の中身を
直接開いています。手順 2 のドラッグをしてから、Applications 側で起動し直してください。

### 使い方

[https://exifsort.web.app/guide](https://exifsort.web.app/guide)

### 不具合報告 / フィードバック

- メール: [support@santaworks.net](mailto:support@santaworks.net)
- GitHub をお使いの方は、このリポジトリの [Issues](https://github.com/satoshi0207/ExifSortPro/issues/new) からでもどうぞ

ベータ版です。どんな小さな違和感でも歓迎します。

### ライセンス

MIT License — [`LICENSE`](LICENSE) 参照。
同梱の ExifTool (Phil Harvey 作) は Artistic / GPL デュアルライセンスで配布されています。

---

## English

### What is ExifSortPro

A macOS app that sorts your photos and videos into folders using their metadata — capture date, camera body, lens, and so on.

- Website: [https://exifsort.web.app/](https://exifsort.web.app/)
- **Copy-only — originals are never modified.** Nothing is moved or renamed, and every run can be rolled back
- One-time purchase (planned), no subscription
- Fully offline, zero telemetry

### Currently in beta

This is not a general release. ExifSortPro is being tested by a small, **invite-only** group.
To ask for an invitation, see [https://exifsort.web.app/details/#beta](https://exifsort.web.app/details/#beta).

### Requirements

| | |
|---|---|
| macOS | **12 Monterey or later** |
| CPU | **Apple Silicon and Intel** (a single universal2 build) |
| File | `ExifSortPro-0.1.0-beta1.dmg` (~77 MB) |

⚠️ **If you have an Intel Mac:** this build has not yet been launched on real Intel hardware.
**Please let us know either way — whether it worked or not.**

### Install

1. Double-click the `.dmg`
2. Drag the icon into the **Applications** folder
3. Launch it from Applications

The app is signed with a Developer ID and notarized by Apple, and the notarization ticket is
stapled to the `.app` itself. **Double-click launches it — no Gatekeeper warning**, and it
works on the very first launch even with no internet connection.

If you see "ExifSortPro is being launched from a disk image", you opened it from inside the
DMG. Do step 2 first, then launch the copy in Applications.

### Usage

[https://exifsort.web.app/guide](https://exifsort.web.app/guide)

### Feedback

- Email: [support@santaworks.net](mailto:support@santaworks.net)
- If you use GitHub, this repo's [Issues](https://github.com/satoshi0207/ExifSortPro/issues/new) work too

This is a beta — even small bits of friction are welcome reports.

### License

MIT License — see [`LICENSE`](LICENSE).
The bundled ExifTool (by Phil Harvey) is distributed under the Artistic / GPL dual license.
