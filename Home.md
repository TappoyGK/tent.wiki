# TenT 開発Wiki

開発の現在の状況、作業順、マイルストーン間の依存関係をこのページにまとめます。

2026年11月27日更新。

## 現在の状況と次の作業

現在のリリースブランチは `release/v0.2.0` です。

**[#21](https://github.com/TappoyGK/tent/issues/21)（内蔵ブラウザのホバーカーソル修正）は [#22](https://github.com/TappoyGK/tent/pull/22) で PR 作成済みです。次は [#23](https://github.com/TappoyGK/tent/issues/23)（メイン領域下端のペイン別最終更新時刻フッター）または [#4](https://github.com/TappoyGK/tent/issues/4)（テキスト選択強化）に着手します。**

設計と後続の作業は [マイルストーン別の実装順](#マイルストーン別の実装順) にまとめています。

## 目次

- [判断基準](#判断基準)
- [主要な依存関係](#主要な依存関係)
- [マイルストーン別の実装順](#マイルストーン別の実装順)
- [ブランチ・リリース運用](#ブランチリリース運用)

## 判断基準

1. **「ターミナル日常操作」→「内蔵ブラウザ強化」→「アーキテクチャ拡張」の順に積む**
   - 毎日触るターミナル体験（`v0.2.0`）を仕上げ、続いて `WKWebView` 固有のブラウザ機能（[#7](https://github.com/TappoyGK/tent/issues/7), [#8](https://github.com/TappoyGK/tent/issues/8)）をまとめて実装する。
   - 状態構造を大きく変えるマルチウィンドウ（[#11](https://github.com/TappoyGK/tent/issues/11)）は単一ウィンドウ機能が揃った後に着手し、手戻りを防ぐ。

---

## 主要な依存関係

以下には実装上の依存だけでなく、先に土台を整えると後続の検証や設計が進めやすい関係も含みます。

```mermaid
flowchart TD
    I4["#4 テキスト選択強化"] --> I1["#1 ペイン内検索 (Cmd+F)"]
    I2["#2 分割ペイン境界リサイズ"] --> I3["#3 フォント変更・設定ファイル"]
    I1 --> I8["#8 ブラウザズーム・URL履歴補完"]
    I3 --> I8
    I7["#7 ブラウザダウンロード対応"] --> I11["#11 マルチウィンドウ"]
    I8 --> I11
```

---

## マイルストーン別の実装順

### `v0.2.0` — ターミナル日常操作の完成

現在のリリースブランチ: `release/v0.2.0`  
毎日使うターミナル操作と AI CLI 連携の使い勝手を一気に引き上げます。

| 順 | イシュー | 内容 | 主な対象領域 |
| --- | --- | --- | --- |
| 1 | [#21](https://github.com/TappoyGK/tent/issues/21) | 内蔵ブラウザでクリック可能な要素にホバーしてもマウスカーソルが変わらない（[#22](https://github.com/TappoyGK/tent/pull/22) レビュー待ち） | `src/macos.rs` |
| 2 | [#23](https://github.com/TappoyGK/tent/issues/23) | メイン領域下端にペイン別最終更新時刻を表示するフッターを追加 | `src/layout.rs`, `src/renderer/`, `src/main.rs` |
| 3 | [#4](https://github.com/TappoyGK/tent/issues/4) | テキスト選択の強化（単語・行選択と端オートスクロール） | `src/app_events.rs`, `src/terminal_pane/selection.rs` |
| 4 | [#2](https://github.com/TappoyGK/tent/issues/2) | 分割ペイン境界のリサイズ対応 | `src/slot/pane_tree.rs`, `src/layout.rs`, `src/state.rs` |
| 5 | [#1](https://github.com/TappoyGK/tent/issues/1) | ペイン内検索（`Cmd+F`）の実装 | `src/terminal_pane/`, `src/renderer/`, `src/browser.rs` |
| 6 | [#3](https://github.com/TappoyGK/tent/issues/3) | フォントサイズ変更（`Cmd++` / `Cmd+-` / `Cmd+0`）と設定ファイル対応 | `src/renderer/`, `src/state.rs`, `src/app_shortcuts.rs` |

### `v0.3.0` — 内蔵ブラウザ強化

`WKWebView` 周りの使い勝手をまとめて底上げします。

| 順 | イシュー | 内容 | 主な対象領域 |
| --- | --- | --- | --- |
| 1 | [#7](https://github.com/TappoyGK/tent/issues/7) | 内蔵ブラウザ（`WKWebView`）のファイルダウンロード対応 | `src/browser.rs` |
| 2 | [#8](https://github.com/TappoyGK/tent/issues/8) | 内蔵ブラウザのページズームと URL 履歴補完 | `src/browser.rs`, `src/state.rs`, `src/renderer/` |

### `v0.4.0` — アーキテクチャ拡張

単一ウィンドウの機能が安定した段階で、マルチウィンドウへ拡張します。

| 順 | イシュー | 内容 | 主な対象領域 |
| --- | --- | --- | --- |
| 1 | [#11](https://github.com/TappoyGK/tent/issues/11) | マルチウィンドウ対応 | `src/main.rs`, `src/browser.rs`, `src/daemon/`, `src/state.rs` |

---

## ブランチ・リリース運用

- `main` ブランチは Ruleset で直プッシュ禁止（PR 経由のみマージ）。
- バージョンごとに使い捨てのリリースブランチ（`release/vX.Y.Z`）を切り、作業ブランチからの PR を集約する（作業 PR は Squash merge）。
- リリース時に `release/vX.Y.Z` → `main` を **Merge commit** でマージし、タグ（`vX.Y.Z`）を打つ（マージ後のブランチ自動削除 ON）。
- `Cargo.toml` のバージョンおよび `CHANGELOG.md` はリリース単位で更新する。
