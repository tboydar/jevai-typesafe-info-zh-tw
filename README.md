# Jevai：TypeSafe AI 的 System One 決策模型 — 正體中文參考文件

> 本倉庫是 **Jev 1.13**（TypeSafe AI 的 System One 決策模型）的第三方正體中文研究整合與示範程式；不是 TypeSafe AI 的官方文件。
> 內容參照公開社群文件與產品官方文件，並以正體中文整理：

| 來源 | 倉庫 | 內容 |
|------|------|------|
| 📄 模型參考文件 | [`Satvik-codes/jevai-info-typesafe`](https://github.com/Satvik-codes/jevai-info-typesafe) | Jev 1.13 概覽、決策原語、LLM 對比、使用案例 |
| 🛠️ 開發者筆記 | [`codaaiteam/jev-typesafe-ai`](https://github.com/codaaiteam/jev-typesafe-ai) | 快速上手、curl 範例、常見使用案例、連結 |

## 選擇試用方式

- **先試介面**　依照 [本機示範說明](demo/README.md) 啟動 Bun 與 Hono，略過金鑰設定即可使用模擬資料。
- **測試真實請求**　[GitHub Pages 測試台](https://tboydar.github.io/jevai-typesafe-info-zh-tw/) 會將金鑰和輸入內容直接送往所選端點。請先確認網址可信任，並使用不含個資的範例。
- **閱讀案例與出處**　[四個應用案例](docs/04-use-cases.md) · [來源整理](docs/sources.md) · [授權條款](LICENSE)


> **實作範圍：** 此 repo 沒有模型分類器、跨供應商路由服務或 agent executor。`demo/src/routing-policy.ts` 是離線參考 helper，尚未串接 Hono API；子代理配額只是未實作的設計建議，不會限制 Claude Code、Codex、Pi 或其他 executor。

---

## Jev 是什麼？

TypeSafe 將 System One 定位為供程式呼叫的決策模型：相較於文字生成，請求指定 state 與問題，API 依問題原語回傳型別化欄位。固定欄位形狀可減少格式解析工作，但**不保證語意判斷正確**；仍須用自己的標註資料驗證輸出並設計人工升級。

**一句話總結：Jev 以語言模型的方式閱讀語言，但「不生成文字」— 它回傳帶校準機率與信心值的型別化答案，讓軟體可以直接採取行動。**

以下資訊引自[社群資料與官方文件](docs/sources.md)，未經本專案獨立測量。

- **延遲**：依模型版本、輸入和服務環境而異；本 repo 未做效能測試
- **API 費率**：TypeSafe Models 頁於 2026-10-14 查核列出 Jev 每百萬 input tokens $0.042、output 免費；費率會變動，且無法只用每次請求固定估價
- **輸出**：依 API schema 回傳型別化欄位；語意正確性仍需評估
- **開發者**：TypeSafe AI；模型版本、API 行為與定價應以查核當日的官方文件為準

---

## 三種問題型別（Decision primitives）

你送給 Jev 的每個問題都是三種原語之一：

| type | 回傳 | 用途 |
|------|------|------|
| `choice` | 1–255 個選項中選一 + 各選項機率 | 路由、分類 |
| `score` | 依 2–10 個有序 levels 回傳 0 起始的機率加權位置，可為小數；`confidence` 是另一個欄位 | 風險、急迫性、品質、契合度 |
| `noul` | 是/否問題的 yes 機率 0–1，沒有獨立信心欄位 | 閘門（gate）、過濾、護欄（guardrail） |

`score` 是有序等級上的位置，不是機率、信心值或校準信心；`confidence` 另行回傳，仍不保證個案正確或適合直接採取高影響動作。請同時檢視選項/等級機率分布，並用自己的標註資料與 holdout 驗證門檻。

每個問題都提供 `type` 與 `instructions`，再加上自己的 `criteria` 形狀；所有問題**並行解析**，共享同一份 state。

```jsonc
{ "type": "noul",   "noul": 0.29 }                        // 布林 · 機率 0–1
{ "type": "choice", "choice": "billing", "confidence": 1.0 } // 單選 · 最多 255 選項
{ "type": "score",  "score": 3.0, "confidence": 1.0 }       // 序數 · 2–10 有序等級
```

---

## 核心特性

- **不生成自由文字** — 回傳型別化欄位；API 錯誤或語意判斷仍需處理
- **固定回應欄位** — 有助於減少文字解析；仍要處理拒答、錯誤與語意錯判
- **輸出隨原語而異** — Choice/Score 提供機率分布與獨立的信心欄位；Score 數值本身不是信心值。Noul 提供 yes 機率，沒有獨立信心值
- **只有三種原語** — noul、choice、score
- **所有問題並行解析** — 對同一份共享 state
- **沒有取樣旋鈕** — temperature 與 top_p 不適用
- **毫秒級而非秒級** — 延遲與輸出長度無關
- **輸出免費** — 成本只隨 input tokens 而變

---

## 快速上手

```bash
curl -X POST https://api.typesafe.ai/v1/systemone \
  -H "Authorization: Bearer $TYPESAFE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "jev-latest",
    "state": "Customer: I was charged twice and I am furious.",
    "questions": {
      "topic":  { "type": "choice", "instructions": "What is the issue about?",
                  "criteria": { "billing": "money problems", "bug": "broken product" } },
      "urgent": { "type": "noul", "instructions": "Escalate to a human now?" }
    }
  }'
```

回應：

```json
{
  "model": "jev-1.13.0",
  "answers": {
    "topic":  { "type": "choice", "choice": "billing", "confidence": 1.0,
                "probabilities": { "billing": 1.0, "bug": 0.0 } },
    "urgent": { "type": "noul", "noul": 0.82 }
  },
  "usage": { "input_tokens": 382, "output_tokens": 55 }
}
```

因為型別固定，你可以用純程式直接依結果分支 — `if (answers.urgent.noul > 0.7)` — 不需要解析、不需要 regex、沒有格式錯誤的風險。

---

## 本機 demo：安裝與使用

### 需求

- [Bun](https://bun.sh) 1.4 以上（`demo/bun.lock` 使用 lockfileVersion 2；demo 使用 Bun 執行 Hono server）

### 啟動

```bash
cd demo
bun install --frozen-lockfile
bun run dev
```

要測試實際 API 時，請在 `demo/` 內把 `.env.example` 複製為 `.env`，填入自己的 `TYPESAFE_API_KEY` 並重啟服務。請勿將金鑰寫入範例檔或提交到 Git。

打開 http://localhost:3000 即可編輯 state 與問題、送出決策請求。`demo/.env.example` 列出支援的環境變數（`TYPESAFE_API_KEY`、選用的 `PORT`）；若想用 `.env` 管理，可複製範例後填入自己的金鑰。

> 沒有 API 金鑰也能直接 `bun run dev`；此時後端會回傳 `demo/src/mock.ts` 產生的模擬回答，僅用來測試 UI 流程，不代表真實模型品質。

---

## 離線模式的對照實驗

在離線模式下，把 `score` 問題的鍵名設為 `risk`，只替換 `state`。下列兩段的前 40 個字元相同，請分兩次送出。

```text
這是一筆示範用退款申請。客服已收到重複扣款的通知，並完成付款紀錄核對。處理結果為今天已退款。
這是一筆示範用退款申請。客服已收到重複扣款的通知，並完成付款紀錄核對。處理結果為今天仍未退款。
```

依[模擬器實作](https://github.com/tboydar/jevai-typesafe-info-zh-tw/blob/b2baaf16ac80e31bc50390b2ffa00539121f4e2b/demo/src/mock.ts)，雜湊輸入是鍵名、分隔符號與 `state.slice(0, 40)`，剛好在「處理結果為」後截斷。兩段文字的 `score` 都是 3，且 `3 + (seed % 7)` 只會產生 3 到 9 的整數。即使 `confidence` 顯示 1，也只適合用來驗證型別、欄位和畫面呈現。評估退款語意判斷時，請將模擬結果與真實模型結果分開記錄。

---

## 與一般 LLM 的比較

| 屬性 | 一般 LLM | Jev 1.13 |
|------|----------|----------|
| 主要功能 | 對話/文字生成或結構化輸出，依產品而異 | typed decision primitives |
| 輸出形式 | 可用 schema/function calling 約束，依 API 支援範圍而異 | Noul、Choice、Score 欄位 |
| 語意正確性 | 需以應用資料評估 | 需以應用資料評估 |
| 機率/信心 | 依模型與 API 介面而異，非通用保證 | Choice/Score 有 confidence；Noul 回傳 yes 機率 |
| 費用 | 依模型、快取與部署 rate card | 依官方 Models 頁查核當日費率 |
| 延遲 | 依模型、輸入與服務環境量測 | 依模型、輸入與服務環境量測 |
| 適合 | 起草、解說、寫程式、對話 | 路由、分流、評分、閘門、審核 |

---

## 常見使用案例

- **路由與分類** — 把 ticket、email、事件或文件送去正確的地方
- **評分與排序** — 把模糊的判斷變成你可以行動的門檻
- **護欄與閘門** — 自動放行簡單案例，升級不確定的案例
- **萃取** — 把自由文字轉成型別化、結構化的欄位

更深入的工作範例（情感分析、搜尋過濾、文章分類、新聞比對）見 [docs/04-use-cases.md](docs/04-use-cases.md)。

---

## 資源連結

- ▶️ **免費試玩（免排隊）：** https://jevtypesafeai.com
- 📖 什麼是 Jev：https://jevtypesafeai.com/what-is-jev
- 🔌 如何使用 API：https://jevtypesafeai.com/how-to-use
- 💵 定價：https://jevtypesafeai.com/pricing
- 🏢 官方網站：https://typesafe.ai
- 📚 官方文件：https://docs.typesafe.ai
- 📦 官方 SDK（JS/TS）：https://github.com/typesafe-ai/typesafe-sdk-js

---

## 專案結構

```text
.
├── README.md                  專案簡介、快速上手與常見問題
├── WORKLOG.md                 建立過程與驗證記錄
├── LICENSE                    MIT 授權
├── docs/
│   ├── 04-use-cases.md        深入使用案例
│   ├── routing-policy.md      分類標籤、路由/額度邊界、子代理政策與查核證據
│   └── sources.md             來源、授權與名詞對照
├── demo/
│   ├── src/index.ts           Hono server：代理 API、提供靜態檔、切換模擬模式
│   ├── src/types.ts           SystemOne 請求/回應型別
│   ├── src/routing-policy.ts  離線路由建議 helper（不連接 proxy 或 executor）
│   ├── src/routing-policy.test.ts  政策 helper 的合成資料測試
│   ├── src/mock.ts            離線模擬回答
│   ├── public/                單頁前端（無框架、無 build step）
│   ├── package.json           demo 啟動指令與相依套件
│   ├── tsconfig.json          TypeScript 設定
│   ├── bun.lock               Bun 相依版本鎖定（lockfileVersion 2）
│   ├── .env.example           環境變數範例
│   └── README.md              demo 安裝、API 與部署說明
└── .github/workflows/
    ├── pages.yml              GitHub Pages 部署流程
    └── test.yml               Demo 型別、打包、測試與 smoke check
```

---

## 🌐 GitHub Pages（線上試用）

靜態前端（`demo/public/`）會透過 GitHub Actions 自動部署到 **https://tboydar.github.io/jevai-typesafe-info-zh-tw/**。

線上版（靜態模式）跟本機 server 版的差別：

| 功能 | 本機 `bun run dev` | GitHub Pages 靜態 |
|------|------------------|-------------------|
| API Token | 由後端讀 `TYPESAFE_API_KEY` | 使用者在網頁「連線設定」填入（僅用於目前頁面） |
| 端點選擇 | 固定官方端點 | 可選官方端點或自訂 HTTPS 端點 |
| 無金鑰 | 離線模擬模式 | 需填 Token 才能呼叫 |
| CORS | 由後端 proxy 解決 | 靠 API 允許跨域（自訂端點若擋 CORS 則無法直接呼叫） |

---

## 常見問題

### 沒有 API 金鑰可以試用嗎？

可以，但僅限本機 server 模式。未設定 `TYPESAFE_API_KEY` 時，`bun run dev` 會進入離線模擬模式；GitHub Pages 靜態版沒有後端可產生模擬回答，因此必須填入自己的 API Token 才能呼叫。

### API Token 會送到哪裡？

靜態頁面會以 `Authorization` 標頭將 Token 送至所選的 HTTPS 端點，不再寫入 `localStorage`。變更端點時會清空 Token，請先選好端點再輸入金鑰。頁面載入時會嘗試清除舊版留下的 `jevai_settings`。本機模式由後端讀取 `TYPESAFE_API_KEY`。

### 自訂端點為什麼可能呼叫失敗？

請使用允許跨域請求的 HTTPS 最終網址。靜態頁面不會跟隨重新導向。本機代理固定連到官方端點，無法代送到自訂網址。

### 模擬回答可以拿來評估模型品質嗎？

不行。離線模擬模式只根據輸入產生固定外觀的示範資料，用途是測試 UI 與整合流程，不代表真實模型輸出或品質。

---

## 授權

本文檔（翻譯與整合）以 **MIT** 授權釋出 — 可自由重複使用。
「Jev」、「System One」與「TypeSafe AI」分別歸屬於其擁有者。
