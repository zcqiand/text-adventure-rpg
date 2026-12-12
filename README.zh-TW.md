# 文字冒險 RPG 遊戲

[English](README.md) | [简体中文](README.zh-CN.md) | 繁體中文 | [日本語](README.ja.md)

單行程、零外部依賴的指令列文字冒險 RPG + 可選 Web/API 層，配套《Harness 工程：圍繞 Claude Code 構建可靠系統》卷一·卷二。

## 快速開始

```bash
pip install -e .          # 安装依赖（Python 3.10+）
text-rpg                  # 核心探索版（书一案例）
text-full-rpg             # 战斗集成版（历史入口，原书二卷三案例；该书已换绑弃用此仓，入口保留）
LLM_MODE=mock text-rpg-web  # Web/API 层（FastAPI，默认 127.0.0.1:8805）
pytest -q                 # 全量测试
```

## Web 前端

`frontend/` 是 React 18 + Vite + TS 單頁（戰鬥版 Web 化：選職業 → 探索 → 戰鬥 → 存讀檔，磷光 CRT 終端風）：

```bash
cd frontend
npm install --registry=https://registry.npmmirror.com
npm run build             # tsc strict + vite 构建门
npm run dev               # vite dev 5805，/api 代理到 8805
```

前端程式碼只寫同源相對 `/api`，dev 由 vite 代理承接；後端 `.env` 設定見 `.env.example`（`LLM_MODE=live` 時接 OpenAI 相容敘事端點，金鑰只放本地 `.env`，絕不入庫）。

## 功能特性

- **雙入口並行**：`text-rpg` 核心探索版 / `text-full-rpg` 戰鬥整合版，共享場景資料
- **Web/API 層**：FastAPI 包戰鬥版狀態機（`text-rpg-web`），React 前端三態遊玩；CLI 入口保持零第三方依賴，API 依賴僅 fastapi+uvicorn
- **場景探索**：`go <方向>` / `look`，敵人在場時無法離開
- **回合制戰鬥**：普通攻擊 + 技能（耗 MP、傷害更高；MP 不足自動降級）
- **三職業**：戰士（高 HP）/ 法師（高 MP）/ 盜賊（高攻）
- **多槽位存檔**：手動 `save`/`load` + 每 5 回合自動 checkpoint（環形保留最近 3 份）
- **撤銷**：`undo` 玩家級回退最近 10 步
- **動態敘事**：可選 LLM 渲染，預設本地確定性模板（零網路依賴）

## 技術棧

| 技術 | 版本 |
| :--- | :--- |
| Python | 3.10+ |
| 標準庫優先 | — |
| 測試框架 | pytest |

> 依賴版本與 `version-lock.json` 的 `version_lock` 一致，不引入 lock 外的庫。

## 配套書籍及章節對映

### 書一《Harness 工程：圍繞 Claude Code 構建可靠系統》（卷一·卷二）

配套版本：`v2.0.0-20260625`（本書第 1—10 章引用原始檔以此 tag 為準；`v2.0.1-20261005` 恢復第 5 章實物 `.claude/settings.json` 並補充測試，引用檔案內容不變）

| 章 | 主題 | 對應原始檔 |
| :--- | :--- | :--- |
| 1 Harness 的由來 | 案例導引 | 倉庫整體結構 |
| 4 上下文治理 | 專案級上下文 | `CLAUDE.md` |
| 5 許可權與沙箱 | 許可權/沙箱/Hooks 實物示例 | `.claude/settings.json` |
| 6 思考行動檢查 | Agent Loop 主迴圈 | `src/text_adventure_rpg/__main__.py` |
| 7 複雜問題分解 | 任務分解 | `src/text_adventure_rpg/engine.py` |
| 8 多檔案修改 | 多檔案協作 | `src/text_adventure_rpg/{scenes,items,npcs}.py` |
| 9 AI 錯誤修正 | 錯誤恢復 | `src/text_adventure_rpg/engine.py` |
| 10 跨會話恢復 | 持久化 | `src/text_adventure_rpg/persistence.py` |

## 快速連結

- [CLAUDE.md](CLAUDE.md) — 開發約定與編碼規範
- [功能規格.md](docs/功能規格.md) — 功能名稱、描述與驗收標準
