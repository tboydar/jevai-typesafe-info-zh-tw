# 來源與整合說明

本倉庫為 **正體中文整合版**，內容改編／翻譯自以下公開社群文件，並加入可執行的 demo 應用：

| 來源 | 倉庫 | 授權 | 使用的內容 |
|------|------|------|-----------|
| 📄 模型參考文件 | [`Satvik-codes/jevai-info-typesafe`](https://github.com/Satvik-codes/jevai-info-typesafe) | 未標示 | 概覽、決策原語、LLM 對比、使用案例 |
| 🛠️ 開發者筆記 | [`codaaiteam/jev-typesafe-ai`](https://github.com/codaaiteam/jev-typesafe-ai) | MIT | 快速上手、curl 範例、常見案例、連結 |

## 名詞對照

| 英文 | 正體中文 |
|------|----------|
| System One decision model | System One 決策模型 |
| classification | 分類 |
| typed answers | 型別化答案 |
| calibrated probabilities | 校準機率 |
| confidence | 信心值 |
| decision primitive | 決策原語 |
| noul | noul（是/否機率，0–1） |
| choice | choice（單選） |
| score | score（有序評分） |
| criteria | criteria（問題附帶的選項或條件定義） |
| routing / triage | 路由 / 分流 |
| guardrail / gate | 護欄 / 閘門 |
| state | 狀態（模型讀取的程式脈絡） |

### 關鍵名詞定義

| 名詞 | 本文件用法 |
|---|---|
| System One | TypeSafe 官方文件中的決策模型能力名稱；不泛指所有 System 1 理論或分類器。 |
| Decision API | 有歧義。本倉庫只在有官方 endpoint 證據時指 TypeSafe 的 `POST /v1/systemone`。 |
| Noul | yes/no 問題的 yes 機率，0–1；不是信心值。 |
| Choice | 固定類別中選一項；官方文件列有各選項機率與 confidence。 |
| Score | 在有序描述等級上的機率加權位置，可為小數；範圍由等級數決定。 |
| unknown | 缺乏足夠證據確認身分、能力、協定或容量；不可自動視為可用。 |
| manual review | 人工裁定/升級結果；不是模型類別猜測。 |

## 官方資源（非本倉庫所有）

- 官網：https://typesafe.ai
- 文件：https://docs.typesafe.ai
- 免費試玩：https://jevtypesafeai.com
- 官方 SDK（JS/TS）：https://github.com/typesafe-ai/typesafe-sdk-js

## 注意事項

- 「Jev」、「System One」與「TypeSafe AI」商標歸屬於其擁有者 TypeSafe AI。
- 第三方社群文件非官方背書；實際行為以官方文件與 API 為準。
- 本 demo 在未設定 `TYPESAFE_API_KEY` 時回傳模擬回答，僅供測試 UI，不代表真實模型輸出。
