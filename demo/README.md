# Jev 決策測試台 — demo（bun + hono）

一個可直接執行的 fullstack demo 網站，用來**快速測試 Jev（TypeSafe AI 的 System One 決策模型）**。

- **後端**：Bun + [Hono](https://hono.dev)，代理 `POST /api/systemone` 到 `https://api.typesafe.ai/v1/systemone`
- **前端**：單頁正體中文 UI（無框架、無 build step），可編輯 state 與任意數量問題，視覺化呈現型別化決策與機率分布

## 快速開始

### 需求

- [Bun](https://bun.sh) 1.4 以上（`bun.lock` 使用 lockfileVersion 2；舊版 Bun 無法讀取）

### 安裝與啟動

```bash
cd demo
bun install

# 有 API 金鑰時，二擇一：
export TYPESAFE_API_KEY=your_key_here
# 或：cp .env.example .env，然後編輯 .env 填入自己的金鑰

bun run dev        # http://localhost:3000
```

`.env.example` 列出支援的環境變數：`TYPESAFE_API_KEY`（API 金鑰）與 `PORT`（選用，預設 `3000`）。`.env` 已列入 `.gitignore`，不應提交金鑰。沒有 API 金鑰時可跳過設定，直接啟動後會進入離線模擬模式。

### GitHub Pages 靜態版（不需後端）

線上試用：**https://tboydar.github.io/jevai-typesafe-info-zh-tw/**

部署的 `demo/public/` 是**純靜態前端**，會自動偵測沒有後端後切換到「靜態模式」：

- 在網頁上「連線設定」填入你自己的 **API Token**（只存於瀏覽器 localStorage；呼叫時作為 `Authorization` 標頭送到你選擇的 API 端點）
- **端點可選**：預設官方 `https://api.typesafe.ai/v1/systemone`，或選「自訂端點…」填其他 URL
- 直接由瀏覽器呼叫該端點（需該端點允許 CORS）

> 部署方式：GitHub Pages 由 [`.github/workflows/pages.yml`](../.github/workflows/pages.yml) 自動發布（push 到 `main` 時觸發）。

### 沒有金鑰也能跑（離線模擬模式）

不設定 `TYPESAFE_API_KEY` 直接 `bun run dev` 即可。此時 `/api/systemone` 會回傳**模擬的決策回答**（見 `src/mock.ts`），頁面上方會顯示「離線模擬模式」橫幅，方便先測試 UI 流程。模擬回答不代表真實模型輸出。

## API

| 方法 | 路徑 | 說明 |
|------|------|------|
| GET | `/api/health` | 回傳 `{ ok, mock, key_set }`，前端用它顯示模式 |
| POST | `/api/systemone` | 代理 TypeSafe API；無金鑰時回傳模擬回答 |

請求體就是 TypeSafe 的 `SystemOneRequest`：

```json
{
  "model": "jev-latest",
  "state": "Customer: I was charged twice and I am furious.",
  "questions": {
    "topic":  { "type": "choice", "instructions": "What is the issue about?",
                "criteria": { "billing": "money problems", "bug": "broken product" } },
    "urgent": { "type": "noul", "instructions": "Escalate to a human now?" }
  }
}
```

回應體：`{ model, answers: { <name>: { type, ... } }, usage }` — 因為型別固定，前端直接依 `answers.urgent.noul > 0.7` 這類條件分支即可，不需要解析。

## 結構

```
demo/
├── src/index.ts       Hono server（代理 + 靜態檔 + mock 切換）
├── src/types.ts       SystemOne 請求/回應型別
├── src/mock.ts        離線模擬回答
├── public/index.html  單頁 UI
├── public/style.css
├── public/app.js
├── package.json       啟動指令與相依套件
├── tsconfig.json      TypeScript 設定
├── bun.lock           Bun 相依版本鎖定（lockfileVersion 2）
└── .env.example       環境變數範例（TYPESAFE_API_KEY、PORT）
```

## 開發驗證

```bash
bunx tsc --noEmit
```

本 demo 目前沒有自動化測試；型別檢查可驗證 `src/` 的 TypeScript 程式碼。
