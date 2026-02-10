# 🚀 如何開始

範本： **[AI辨識收據範本](https://docs.google.com/spreadsheets/d/1-SsjJiuG6Cti5zD1-y2Uo7ZuEG3O1sqvAqHFd89CToU/edit?usp=sharing)** 複製專用的 Google Sheet 範本。(👉 [點我複製試算表範本](https://docs.google.com/spreadsheets/d/1-SsjJiuG6Cti5zD1-y2Uo7ZuEG3O1sqvAqHFd89CToU/copy))

您可以選擇以下任一種方式開始使用：

### ⚡ 方法一：複製試算表 (推薦)

已有設定好的範本試算表，直接複製副本即可保留大部分格式與腳本架構。（需重新授權並設定 API Key）

#### 一、前置作業

1. 確認要放置 AI 辨識收據 Google 試算表的雲端硬碟資料夾，並且建立放置收據圖片的資料夾。

   ![001_setup_create-folders.png](images/getting-started/001_setup_create-folders.png)

2. 複製試算表範本，複製該份試算表到指定資料夾，選擇一種方式複製即可。
   1. [點我進入AI辨識收據範本](https://docs.google.com/spreadsheets/d/1-SsjJiuG6Cti5zD1-y2Uo7ZuEG3O1sqvAqHFd89CToU/edit?usp=sharing)。
      1. 檔案 > 建立副本 > 選擇目標資料夾 > 建立副本
   2. [點我複製試算表範本](https://docs.google.com/spreadsheets/d/1-SsjJiuG6Cti5zD1-y2Uo7ZuEG3O1sqvAqHFd89CToU/copy)
      1. 進入畫面會顯示警示，表示說這個試算表有設定 App Script（為了自動辨識收據的必要設定）。

         ![002_1_spreadsheet_copy-warning.png](images/getting-started/002_1_spreadsheet_copy-warning.png)

      2. 點擊「建立副本」按鈕，會直接建立在雲端硬碟最外層目錄。
      3. （建議）移動試算表，點擊左上角的資料夾「移動」試算表。

         ![002_2_spreadsheet_click-move.png](images/getting-started/002_2_spreadsheet_click-move.png)

         ![002_3_spreadsheet_move.png](images/getting-started/002_3_spreadsheet_move.png)

#### 二、設定 App Script API Key 與資料夾 ID

1. 複製完成後，開啟該份試算表，點擊上方選單的「擴充功能」>「Apps Script」。

   ![003_1_app-script_basic-setup.png](images/getting-started/003_1_app-script_basic-setup.png)

2. 將 `Config.gs` 中的 `API_KEY` 替換為您的 [Google Gemini API Key](https://aistudio.google.com/app/apikey)。

   ![003_2_app-script_find-config.png](images/getting-started/003_2_app-script_find-config.png)

   1. 搜尋「Google AI Studio」，進入 Google AI Studio

      ![003_3_app-script_search-ai-studio.png](images/getting-started/003_3_app-script_search-ai-studio.png)

   2. 選擇左下「Get API key」

      ![003_4_api-key_get-key.png](images/getting-started/003_4_api-key_get-key.png)

   3. 建立新的或是使用舊的 API Key
      1. 建立新的 API Key
         1. 點選右上 Create API key

            ![003_5_api-key_create.png](images/getting-started/003_5_api-key_create.png)

         2. 填入 Name your key (可辨識名稱即可)
         3. 選擇專案（不一定要新建，可以直接用 Default Gemini Project）

            ![003_6_api-key_input-info.png](images/getting-started/003_6_api-key_input-info.png)

      2. 複製 API Key
         1. 點擊要使用的 Key 的 Key 欄位。

            ![003_7_api-key_find-item.png](images/getting-started/003_7_api-key_find-item.png)

         2. 找到 「API Key」 項目（應該在第一項資訊）
         3. 點擊後方的複製按鈕

            ![003_8_api-key_copy.png](images/getting-started/003_8_api-key_copy.png)

   4. 取代 `Config.gs` 中的「YOUR_GEMINI_API_KEY_HERE」為剛才複製的 API Key。

      ![003_9_api-key_replace.png](images/getting-started/003_9_api-key_replace.png)

3. 將 `FOLDER_ID` 替換為您存放收據圖片的 Google Drive 資料夾 ID。
   1. 在雲端硬碟開啟要放置收據的資料夾。
   2. 觀看網址列，格式為：`https://drive.google.com/drive/folders/YOUR_FOLDER_ID`
   3. 將 folders/ 後面那串 `YOUR_FOLDER_ID` 複製起來

      ![003_10_folder-id_google-drive.png](images/getting-started/003_10_folder-id_google-drive.png)

   4. 取代 `Config.gs` 中的「YOUR_FOLDER_ID」為剛才複製的資料夾 ID。

      ![003_11_folder-id_replace.png](images/getting-started/003_11_folder-id_replace.png)

4. (選填) 設定 `SHEET_TAB_NAME`。
   1. 預設為 "發票紀錄"。

      ![003_13_sheet_tab.png](images/getting-started/003_13_sheet_tab.png)

   2. 若您想指定寫入特定分頁，請修改此變數。
   3. 若找不到指定名稱的分頁，程式會自動寫入「第一個」分頁。

      ![003_14_sheet_rename-tab.png](images/getting-started/003_14_sheet_rename-tab.png)

5. 儲存專案。

   ![003_12_app-script_save.png](images/getting-started/003_12_app-script_save.png)


#### 三、測試是否成功

為了確認試算表 App Script 正常運作，建議建立試算表後一定要測試。

1. 上傳一張收據圖片到指定雲端資料夾。（如果不放圖片就會顯示錯誤）
   [測試收據圖片](images/getting-started/example_reciept.jpg)

   ![004_1_test_upload-receipt.png](images/getting-started/004_1_test_upload-receipt.png)

2. 點擊上方工具列，儲存旁邊的 Run（執行）。

   ![004_2_test_run-function.png](images/getting-started/004_2_test_run-function.png)

   - 如果尚未設定權限，會顯示警告視窗，依照視窗指示完成授權。

     ![004_3_test_auth-warning.png](images/getting-started/004_3_test_auth-warning.png)

3. 確認下方訊息列有顯示「執行完成」。

   ![004_4_test_execution-log.png](images/getting-started/004_4_test_execution-log.png)

4. 檢查試算表是否自動填入資料。（檢查完後可以刪除圖片與該列資料）

   ![004_5_test_result.png](images/getting-started/004_5_test_result.png)

#### 四、設定授權

如果沒有設定授權，在執行測試或是手動觸發時，會彈出授權視窗，請依照指示完成授權。

1.  畫面上顯示警告「Google 未驗證此應用程式 (Google hasn’t verified this app)」。
2.  點擊左下文字「進階 (Advanced)」。

    ![006_1_auth_setup.png](images/getting-started/006_1_auth_setup.png)

3.  點擊「前往 [專案名稱]（不安全）(Go to [Project Name] (unsafe))」。

    ![006_2_auth_advanced.png](images/getting-started/006_2_auth_advanced.png)

4.  勾選所有項目，點擊「允許 (Allow)」。

    ![006_3_auth_select-all.png](images/getting-started/006_3_auth_select-all.png)

#### 五、設定觸發條件

1. 在 Apps Script 編輯器中，點擊左側選單的時鐘圖示（觸發條件 Triggers ）。

   ![005_1_trigger_menu.png](images/getting-started/005_1_trigger_menu.png)

2. 點擊右下角的「新增觸發條件（Add Trigger）」。

   ![005_2_trigger_list.png](images/getting-started/005_2_trigger_list.png)

3. 設定 Add Trigger for Analysis Reciept
   1. 選擇要執行的函式 (Choose which function to run)，設定為 `processReceipts`（預設）。
   2. 選擇要執行的事件類型 (Select event source)，設定為 `Time-driven`（時間驅動）。
   3. 選擇時間類型 (Select type of time based trigger)，設定為 `Minutes timer`（分鐘計時器）。
   4. 選擇時間間隔 (Select minute interval)，設定為 `Every minute`（每 1 分鐘）。

      ![005_3_trigger_add-event.png](images/getting-started/005_3_trigger_add-event.png)

4. 儲存觸發條件。（如果沒有授權，會出現授權警告視窗，請依照指示完成授權）

   ![005_4_trigger_add-error.png](images/getting-started/005_4_trigger_add-error.png)

   ![005_5_trigger_added-list.png](images/getting-started/005_5_trigger_added-list.png)

---

### 🆕 方法二：建立全新的試算表

如果您想從頭開始，或整合進現有的記帳表：

1. 建立一個新的 Google 試算表。
2. 在第一列設定以下標題：
   - 日期 | 時間 | 店名 | 合計金額 | 詳細資料 | 上傳者 | 照片網址
3. （選填）把分頁改名為「發票紀錄」。（參考下方的 Q&A）
4. 點選 `擴充功能` > `Apps Script`。
5. 將本專案的程式碼複製進去，包含：
   - `Code.gs`
   - `Config.gs`
     - 複製 `Config.example.gs` 並重新命名為 `Config.gs`
   - `GeminiAPI.gs`
6. 跟著方法一的指示，從「設定 App Script」開始接下去。

---

### 注意

- 當您複製舊的試算表時，會把觸發條件 **不會** 一起複製過去，請務必重新設定觸發條件。
- 當圖片刪除時，記錄在表單上的項目並不會被清除。
- 重新上傳圖片會重複記錄。

---

## Q&A

### Q: 如果有多重分頁，又不想命名為「發票紀錄」，可以嗎？

A: 可以，請修改 `Config.gs` 中的 `SHEET_TAB_NAME` 變數。（建議）

### Q: 如果權限設置錯誤（少選選項），要重設怎麼辦？

A: 最簡單的方式，重新複製。或是照以下方式重設：

1. 點擊左側選單的「專案設定（Project settings）」。

   ![007_1_reauth_setup.png](images/getting-started/007_1_reauth_setup.png)

2. 一般設定中，勾選顯示 appsscript.json 檔案。

   ![007_2_reauth_select-file.png](images/getting-started/007_2_reauth_select-file.png)

3. 回到編輯器，點擊 appsscript.json 檔案，把以下程式碼貼上到圖中框選的位置。

   ![007_3_reauth_add-config.png](images/getting-started/007_3_reauth_add-config.png)

   ```json
   {
     "oauthScopes": [
       "https://www.googleapis.com/auth/spreadsheets",
       "https://www.googleapis.com/auth/drive",
       "https://www.googleapis.com/auth/script.external_request"
     ]
   }
   ```

4. 重新執行測試或手動觸發，會再次跳出授權視窗。

### Q: 如果旅行結束後，想停止運作該怎麼做？

A: 直接刪除觸發條件即可。

![008_qna_1_delete-trigger.png](images/getting-started/008_qna_1_delete-trigger.png)
