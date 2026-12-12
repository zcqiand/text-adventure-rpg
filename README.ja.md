# テキストアドベンチャー RPG ゲーム

[English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | 日本語

シングルプロセス・外部依存ゼロのコマンドライン テキストアドベンチャー RPG＋オプションの Web/API 層。『Harnessエンジニアリング：Claude Codeを中心に築く信頼できるシステム』第1巻・第2巻の付属リポジトリです。

## クイックスタート

```bash
pip install -e .          # 依存関係のインストール（Python 3.10+）
text-rpg                  # コア探索版（書籍1のケース）
text-full-rpg             # 戦闘統合版（歴史的エントリ。旧書籍2 第3巻のケース。同書籍はリバインドで本リポジトリの使用を廃止しましたが、エントリは保持）
LLM_MODE=mock text-rpg-web  # Web/API 層（FastAPI、デフォルトは 127.0.0.1:8805）
pytest -q                 # 全量テスト
```

## Web フロントエンド

`frontend/` は React 18 + Vite + TS のシングルページアプリです（戦闘版の Web 化：職業選択 → 探索 → 戦闘 → セーブ/ロード。燐光 CRT ターミナル風）：

```bash
cd frontend
npm install --registry=https://registry.npmmirror.com
npm run build             # tsc strict + vite ビルドゲート
npm run dev               # vite dev 5805、/api は 8805 にプロキシ
```

フロントエンドのコードは同源相対の `/api` のみを書き、dev 時は vite のプロキシが受け持ちます。バックエンドの `.env` 設定は `.env.example` を参照してください（`LLM_MODE=live` の場合は OpenAI 互換のナラティブエンドポイントに接続。キーはローカルの `.env` のみに置き、絶対にコミットしないこと）。

## 機能

- **デュアルエントリ並行**：`text-rpg` コア探索版／`text-full-rpg` 戦闘統合版。シーンデータは共有
- **Web/API 層**：FastAPI が戦闘版のステートマシンをラップ（`text-rpg-web`）。React フロントエンドで 3 状態すべてをプレイ可能。CLI エントリはサードパーティ依存ゼロを維持し、API の依存は fastapi+uvicorn のみ
- **シーン探索**：`go <方向>`／`look`。敵が在場する間は離脱不可
- **ターン制戦闘**：通常攻撃＋スキル（MP 消費・高ダメージ。MP 不足時は自動で格下げ）
- **3 職業**：戦士（高 HP）／魔法使い（高 MP）／盗賊（高攻撃力）
- **マルチスロットセーブ**：手動 `save`／`load`＋5 ターンごとの自動チェックポイント（リング保持で最新 3 件）
- **取り消し**：`undo` でプレイヤーレベルの直近 10 ステップをロールバック
- **動的ナラティブ**：LLM 描写は任意。デフォルトはローカル決定論テンプレート（ネットワーク依存ゼロ）

## 技術スタック

| 技術 | バージョン |
| :--- | :--- |
| Python | 3.10+ |
| 標準ライブラリ優先 | — |
| テストフレームワーク | pytest |

> 依存バージョンは `version-lock.json` の `version_lock` と一致させており、lock 外のライブラリは導入しません。

## 書籍と章の対応

### 書籍1『Harnessエンジニアリング：Claude Codeを中心に築く信頼できるシステム』（第1巻・第2巻）

対応バージョン：`v2.0.0-20260625`（本書の第1〜10章が参照するソースファイルはこのタグが正。`v2.0.1-20261005` で第5章の実物 `.claude/settings.json` を復元しテストを補足。参照ファイルの内容は不変）

| 章 | トピック | 対応ソースファイル |
| :--- | :--- | :--- |
| 1 Harness の由来 | ケース導入 | リポジトリ全体構成 |
| 4 コンテキストガバナンス | プロジェクトレベルのコンテキスト | `CLAUDE.md` |
| 5 権限とサンドボックス | 権限／サンドボックス／Hooks の実物例 | `.claude/settings.json` |
| 6 思考・行動チェック | Agent Loop メインループ | `src/text_adventure_rpg/__main__.py` |
| 7 複雑な問題の分解 | タスク分解 | `src/text_adventure_rpg/engine.py` |
| 8 マルチファイル修正 | 複数ファイル連携 | `src/text_adventure_rpg/{scenes,items,npcs}.py` |
| 9 AI による誤り修正 | エラーリカバリ | `src/text_adventure_rpg/engine.py` |
| 10 セッション横断の復元 | 永続化 | `src/text_adventure_rpg/persistence.py` |

## クイックリンク

- [CLAUDE.md](CLAUDE.md) — 開発規約とコーディング規範
- [功能规格.md](docs/功能规格.md) — 機能名・説明・受け入れ基準
