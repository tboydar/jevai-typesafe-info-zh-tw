# Jev 決策測試台 — demo（bun + hono）

一個可直接執行的 fullstack demo 網站，用來**快速測試 Jev（TypeSafe AI 的 System One 決策模型）**。

- **後端**：Bun + [Hono](https://hono.dev)，代理 `POST /api/systemone` 到 `https://api.typesafe.ai/v1/systemone`
- **前端**：單頁正體中文 UI（無框架、無 build step），可編輯 state 與任意數量問題，視覺化呈現型別化決策與機率分布
- `src/routing-policy.ts` 是離線參考函式，示範依明確能力、API 存取、協定和容量選候選、估算已知 API rate card 下費用並限制 retry；它不呼叫服務、不讀取訂閱，也未串接到 Hono proxy。
- 此 repo 沒有 agent executor、subagent spawn API 或執行層硬限制；子代理配額僅是未實作的設計建議。
- `score` 是有序等級機率的加權位置，不是信心值；回應中的 `confidence` 是另一欄位，不能當成分類正確率或直接行動保證。

## 快速開始

### 需求

- [Bun](https://bun.sh) 1.4 以上（`bun.lock` 使用 lockfileVersion 2；舊版 Bun 無法讀取）

### 安裝與啟動

```bash
cd demo
bun install --frozen-lockfile
bun run dev        # http://localhost:3000
```

要測試實際 API 時，請把 [`.env.example`](.env.example) 複製為 `.env`，在本機填入自己的 `TYPESAFE_API_KEY` 並重啟服務。請勿修改範例檔或提交金鑰。

`.env.example` 列出支援的環境變數：`TYPESAFE_API_KEY`（API 金鑰）與 `PORT`（選用，預設 `3000`）。`.env` 已列入 `.gitignore`，不應提交金鑰。沒有 API 金鑰時可跳過設定，直接啟動後會進入離線模擬模式。

### GitHub Pages 靜態版（不需後端）

線上試用：**https://tboydar.github.io/jevai-typesafe-info-zh-tw/**

部署的 `demo/public/` 是**純靜態前端**，會自動偵測沒有後端後切換到「靜態模式」：

- 在網頁上「連線設定」填入你自己的 **API Token**（頁面不會將它寫入瀏覽器儲存空間。呼叫時作為 `Authorization` 標頭送到你選擇的 API 端點）
- **端點可選**：預設官方 `https://api.typesafe.ai/v1/systemone`，或選「自訂端點…」填入可信任的 HTTPS 網址。變更端點會清空 Token，請先確認網址再輸入金鑰。請求不會跟隨重新導向。
- 直接由瀏覽器呼叫該端點（需該端點允許 CORS）

> 部署方式：[`.github/workflows/pages.yml`](../.github/workflows/pages.yml) 只在 push 到 `main` 或手動觸發時發布；pull request 沒有 Pages 預覽。

### 沒有金鑰也能跑（離線模擬模式）

不設定 `TYPESAFE_API_KEY` 直接 `bun run dev` 即可。此時 `/api/systemone` 會回傳**合成 mock 回答**（見 `src/mock.ts`），頁面上方會顯示「離線模擬模式」橫幅，方便先測試 UI 流程。Mock 中的分數、機率與信心值都不是 Jev 模型輸出或評測結果。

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

CI 使用 Bun 1.4.3（與目前 lockfile 相容），執行完整檢查：

~~~sh
bun install --frozen-lockfile
bun run typecheck
bun build src/index.ts --target=bun --outdir /tmp/jev-demo-build
bun run test
node --check public/app.js
~~~

`typecheck` 使用固定版本的 TypeScript CLI。GitHub Pages 發布的是 `demo/public/` 靜態檔，沒有建置步驟；上面的 Bun bundle 命令檢查 Hono server，不是 Pages artifact。

本 repo 沒有 lint 設定或 lint script。離線測試只使用合成資料，檢查政策 helper 與 Hono mock smoke path；它們不驗證 Jev、Laya、OpenAI、Microsoft 的真實表現、API 額度或 executor 限制。
