# dotrs-audio ドキュメント (`dotrs-audio-doc`)

`dotrs-audio`（`v0.1.12`・`dotrs` v1.3 基盤・外部 `crates.io` 依存ゼロ・`#![no_std]` + `alloc`・Panic-Free・Windows / Linux 3 環境実機検証済み）の公式日本語仕様リファレンスおよびコード例辞典リポジトリです（全 19 ドメイン・891 固有公開シンボル・全 529 `.md` ファイル）。

## ドキュメントの入口

* **[仕様リファレンス (`./docs/index.md`)](./docs/index.md)** — 全 19 ドメイン・公開型・定数・トレイト・メソッド仕様
* **[コード例辞典 (`./examples/index.md`)](./examples/index.md)** — `docs/` と 1 対 1 で対応する Panic-Free・添字ゼロの実践コード例集
* **導入・設計ガイド**
  * [はじめに（導入・Cargo Features・最小構成・クイックスタート）](./docs/guides/getting-started.md)
  * [アーキテクチャと安全設計（2 ステージ DAG・安全弁 4 点・0 ULP 決定論）](./docs/guides/architecture-and-safety.md)
  * [OS バックエンドと 3 環境実機検証（WASAPI・PulseAudio・ALSA・非リンク監査）](./docs/guides/backends-and-verification.md)

## 関連リポジトリ

| リポジトリ | 役割 |
| :--- | :--- |
| **[`dotrs`](https://github.com/fsharper187/dotrs)** | 基盤となる外部依存ゼロ・`#![no_std]` Rust 独自標準ライブラリ本体（v1.3 / `1.3.0`） |
| **[`dotrs-doc`](https://github.com/fsharper187/dotrs-doc)** | `dotrs` 本体の公式日本語仕様リファレンスおよびコード例辞典 |
| **[`dotrs-audio`](https://github.com/fsharper187/dotrs-audio)** | オーディオ統合ライブラリ本体（`v0.1.12`・全 5 ライブラリクレート・17 Cargo Features・3 環境実機テストおよび非リンク監査） |
| **`dotrs-audio-doc`**（本リポジトリ） | `dotrs-audio` の公式日本語仕様リファレンス、ガイドおよび実践コード例辞典（全 19 ドメイン・891 固有公開シンボル・全 529 `.md` ファイル） |
| **`dotrs-audio-cli`** | `dotrs-audio` を活用するコマンドライン再生・変換・診断ツール（関連応用リポジトリ） |
| **`dotrs-games`** | `dotrs` および `dotrs-audio` を活用するゲームサンプル・検証リポジトリ群 |

## 開発体制（AI 駆動開発について）

本プロジェクトは、オーナー自身によるアーキテクチャ方針・機能取捨選択・厳格な設計規約および実機検証ゲートの統制のもと、以下の AI ツールを用いて構築しています。

* **要件整理・仕様策定・詳細チャンク設計：** Gemini (Carbon High)
* **ソースコード生成・テスト実装・ドキュメント構築：** Antigravity および Gemini (Carbon High)

## デュアルライセンス（`MITNC-1.0 OR Commercial`）

本リポジトリ（`dotrs-audio-doc`）および対象ライブラリ本体（`dotrs-audio`）は、通常の標準 MIT ライセンスではなく、以下のいずれかの条件を選択して利用できる **`MITNC-1.0 OR Commercial` デュアルライセンス** で提供されます。

1. **MIT + NO CLAUDE License（Version 1.0 / `MITNC-1.0`）** — 全文は [LICENSE-MITNC](./LICENSE-MITNC) を参照してください。
2. **個別商用ライセンス（`Commercial`）** — `MITNC-1.0` の除外対象に該当する組織・用途、または非 OSI 条項・下流保持義務を回避して商用・プロプライエタリ製品へ組み込む場合に必要です。詳細は [LICENSE-COMMERCIAL](./LICENSE-COMMERCIAL) を参照してください。

* デュアルライセンス選択規約：[LICENSE](./LICENSE)
* 参照公開標準仕様・クリーンルーム実装声明：[THIRD-PARTY-NOTICES.md](./THIRD-PARTY-NOTICES.md)
* 個別商用ライセンス問い合わせ窓口（個人メールアドレスは掲載していません）：
  * リポジトリ：<https://github.com/fsharper187/dotrs-audio>
  * オーナーアカウント：<https://github.com/fsharper187>

## コントリビューション・権利帰属に関する方針

本プロジェクトは開発者自身の用途およびサプライチェーン安全性・単独著作権保持の維持のため、**外部からの Pull Request（コードおよびドキュメントの双方）は一切受け付けておりません**。個別商用ライセンス契約や権利に関するご相談は、上記 GitHub アカウント経由でご連絡ください。

## 免責事項・商標について

* 本プロジェクトは個人の独立した研究開発プロジェクトであり、Microsoft Corporation とは一切関係ありません（提携、承認、後援、支援等を受けたものではありません）。記載されている `.NET`、`C#`、`Windows`、`WASAPI` 等の名称は、米国 Microsoft Corporation の米国およびその他の国における登録商標または商標です。
* 本プロジェクトは Google LLC とも提携・承認等の関係にはありません。記載されている `Gemini` および関連ツール名称は Google LLC の商標です。
* 本プロジェクトは Anthropic, PBC とも提携・承認等の関係にはありません。記載されている `Claude` および `ClaudeBot` は Anthropic, PBC の商標です。
