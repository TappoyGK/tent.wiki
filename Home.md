# TenT 開発Wiki

開発の現在の状況、作業順、マイルストーン間の依存関係をこのページにまとめます。

2026年11月29日更新。

## 現在の状況と次の作業

現在のリリースブランチは `release/v0.2.0`、リリース PR は [#25](https://github.com/TappoyGK/tent/pull/25)（Draft）です。

**次は [#40](https://github.com/TappoyGK/tent/issues/40)（GUI が読んだ設定をデーモンに渡し、`shell` と `scrollback_bytes` のずれをなくす）に着手します。**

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
    I40["#40 GUI設定をデーモンへ連携"] --> I39["#39 設定エラー・警告のGUI通知"]
    I7["#7 ブラウザダウンロード対応"] --> I11["#11 マルチウィンドウ"]
    I8["#8 ブラウザズーム・URL履歴補完"] --> I11
```

---

## マイルストーン別の実装順

### `v0.2.0` — ターミナル日常操作の完成

現在のリリースブランチ: `release/v0.2.0`  
毎日使うターミナル操作と AI CLI 連携の使い勝手を一気に引き上げます。

| 順 | イシュー | 内容 | 主な対象領域 |
| --- | --- | --- | --- |
| 1 | [#40](https://github.com/TappoyGK/tent/issues/40) | GUI が読んだ設定をデーモンに渡し、`shell` と `scrollback_bytes` のずれをなくす | `src/daemon/`, `src/config.rs`, `src/terminal_pane/`, `README.md` |
| 2 | [#39](https://github.com/TappoyGK/tent/issues/39) | `config.toml` の構文エラーと警告を GUI で知らせる（通知方式は着手前に合意） | `src/config.rs`, `src/renderer/`, `src/main.rs` |

### `v0.3.0` — 内蔵ブラウザ強化

`WKWebView` 周りの使い勝手をまとめて底上げします。

| 順 | イシュー | 内容 | 主な対象領域 |
| --- | --- | --- | --- |
| 1 | [#7](https://github.com/TappoyGK/tent/issues/7) | 内蔵ブラウザ（`WKWebView`）のファイルダウンロード対応 | `src/browser/` |
| 2 | [#8](https://github.com/TappoyGK/tent/issues/8) | 内蔵ブラウザのページズームと URL 履歴補完 | `src/browser/`, `src/platform/`, `src/state.rs` |

### `v0.4.0` — アーキテクチャ拡張

単一ウィンドウの機能が安定した段階で、マルチウィンドウへ拡張します。

| 順 | イシュー | 内容 | 主な対象領域 |
| --- | --- | --- | --- |
| 1 | [#11](https://github.com/TappoyGK/tent/issues/11) | マルチウィンドウ対応 | `src/platform/`, `src/main.rs`, `src/browser/`, `src/daemon/`, `src/state.rs` |

---

## ブランチ・リリース運用

- `main` ブランチは Ruleset で直プッシュ禁止（PR 経由のみマージ）。
- バージョンごとに使い捨てのリリースブランチ（`release/vX.Y.Z`）を切り、作業ブランチからの PR を集約する（作業 PR は Squash merge）。
- リリース時に `release/vX.Y.Z` → `main` を **Merge commit** でマージし、タグ（`vX.Y.Z`）を打つ（マージ後のブランチ自動削除 ON）。
- `Cargo.toml` のバージョンおよび `CHANGELOG.md` はリリース単位で更新する。
