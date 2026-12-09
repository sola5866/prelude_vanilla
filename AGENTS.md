# AGENTS.md

このリポジトリは Minecraft Bedrock Edition の Resource Pack アドオンを管理するモノレポです。`addons/*` の各ディレクトリが、独立して配布可能な 1 つのパックを表します。

## ドキュメントの構成

- `addons/*`: アドオンの編集対象（個別規約は [addons/AGENTS.md](addons/AGENTS.md)）
- `tools/`: Python 3.12+ / `uv` ベースのビルド・検証・整形・開発支援ツール
- `docs/`: 技術仕様（`docs/build/`, `docs/validation/`, `docs/development/`, `docs/release/`）
- `.github/workflows/`: CI・リリース条件（ビルドや検証を変更する場合は整合性を維持する）
- `dist/`: ビルド成果物の出力先（Git 管理外）

文書と実装・Workflow に差異がある場合は、確認した差異と影響を報告してから修正します。

## 設計・作業原則

- **アドオンの独立性と互換性**: 各アドオンは単独でビルド・配布可能とし、他アドオンへの依存を追加しない。Minecraft が参照するディレクトリ構成・ファイル名・大文字小文字を維持する。
- **自動検出の維持**: アドオン名をハードコーディングせず、`addons/*` の走査で検出する。
- **最小差分**: 依頼に含まれないリネーム、一括整形、仕様変更は行わない。ディレクトリ移動・ビルド方式変更・互換性に影響する変更は事前に確認を求める。
- **機密・ローカル設定**: `.env` は読み取らない。設定項目の確認には `.env.example` を使用する。
- **文字コード**: Markdown・JSON・設定ファイルは UTF-8 で読み書きする。

## 検証とビルド

通常の変更後は次を実行します。

```bash
uv run python tools/validate/validate.py
```

配布内容またはビルド処理に影響する変更後は、全アドオンをビルドして成果物を確認します。

```bash
uv run python tools/build/build-all.py --version 99.99.99-test
```

検証を実行できなかった場合や GitHub Actions 未実行の場合は、成功扱いにせず未確認範囲と理由を報告します。
