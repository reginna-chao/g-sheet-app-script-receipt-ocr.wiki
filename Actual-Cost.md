# 💰 實際費用

雖然主要依賴 Google Cloud Platform (GCP) 的免費額度，但若超過額度仍會產生費用。

- **Google Cloud Vision API**: 每月前 1,000 次呼叫免費。個人與家庭使用通常難以超過。
- **Google Gemini API**: 依照目前的定價策略。

## 🆓 關於 Gemini API 的 Free Tier (免費層級)

在 Google AI Studio 中，如果您的 API Keys 顯示為 **Free Tier**，則**不會產生費用**。

### 1. 💸 費用與帳單

- **完全免費**：在 Free Tier 下，您不需要綁定信用卡或設定 Google Cloud 帳單 (Billing)，也不會因為調用 API 而被扣款。
- **無意外扣款**：如果您超過了免費層級的限額（例如 RPM 每分鐘請求數或 RPD 每日請求數），系統只會回傳 `429 Too Many Requests` 錯誤，強制停止服務，而**不會**自動轉為付費模式產生帳單。

### 2. 🔒 免費層級的代價（隱私權限制）

這是最需要注意的一點。根據 Google 官方條款：

> 在 Free Tier 下，您輸入的內容 (Prompts) 和 AI 產出的結果，Google **可能會用於改進其產品與模型**。

**建議**：如果您處理的是公司敏感資料或個人私密資訊（如身分證字號、信用卡號等），**建議不要在 Free Tier 下使用**。若要確保資料不被用於訓練，則需要升級到 Pay-as-you-go（付費）方案。

### 3. ⚖️ 免費層級 vs. 付費層級

| 項目         | Free Tier (免費層級)           | Pay-as-you-go (付費層級)        |
| :----------- | :----------------------------- | :------------------------------ |
| **費用**     | **$0 (免費)**                  | 按使用量計費 (Token 計費)       |
| **資料隱私** | 資料可能被用於改進 Google 服務 | **資料不會用於訓練模型**        |
| **速率限制** | 較嚴格 (如 RPD 較低)           | 較寬鬆，可視需求申請提升        |
| **主要用途** | 學習、個人測試、原型開發       | 正式環境 (Production)、商業應用 |

### 4. 🔍 如何確認我是否在 Free Tier？

在 [Google AI Studio](https://aistudio.google.com/) 介面左側點選 "API Keys"，查看該 API Key 所屬的專案：

- 如果按鈕顯示 "Set up billing"，代表您目前還沒綁定付費帳戶，絕對是 **Free Tier**。
- 如果配額資訊欄位明確標示為 **Free Tier**，就不必擔心會有帳單。

---

_(此處可放入 GCP 帳單截圖或 API 使用量圖表作為範例)_

> ![GCP Cost Example](path/to/screenshot_placeholder.png)
