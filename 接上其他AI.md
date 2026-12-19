# 把小焙和 Claude Code 接上共用筆記

倉庫（預定）：`kaoyiten-source/ai-shared-notes`（私人）
寶焙這邊 GitHub 授權已成功；還差在安裝頁選 **All repositories** 按 Install / Save，寶焙才能建這個新倉庫並推文件。只選現有倉庫的話，之後新建的共用筆記倉庫不會自動在存取清單裡，還要再回安裝頁加一次。

## 1. 小焙（ChatGPT）
1. 在 ChatGPT 設定裡找到連接器／應用程式，連上 GitHub，用同一個 GitHub 帳號登入授權。
2. 授權時把 `ai-shared-notes` 這個倉庫選進去（倉庫建好後才選得到）。
3. 回到跟小焙的對話，貼下面這段：

> 以後我們有一個共用交接倉庫 `kaoyiten-source/ai-shared-notes`，是私人 GitHub 倉庫，寶焙（Muse）、你（小焙）和 Claude Code 共用。開始重要工作前先讀倉庫裡的 `STATUS.md` 和相關專案檔，不要叫我重複交代已寫的事。做完事把進度寫回對應專案檔，並在 `handoffs/` 留一則 dated 交接（任務、進度、偏好、踩過的坑），檔名 `YYYY-MM-DD-小焙-主題.md`。改別人寫的內容保留原文、只動指定處；有衝突註明不要默默覆蓋。不放密碼和金鑰。品牌名永遠寫「格鬥甜點」。現在先讀 README 和 STATUS，讀完告訴我你理解的目前進行中事項。

如果小焙那邊只能讀、不能寫：它把要交接的內容整理成一段文字給你，你貼回寶焙這邊，寶焙代寫進倉庫。不用自己整理格式。

## 2. Claude Code
在你平常跑 Claude Code 的電腦上，把倉庫 clone 下來（私人倉庫要用你自己的 GitHub 登入）：

```bash
git clone https://github.com/kaoyiten-source/ai-shared-notes.git
```

然後在 Claude Code 裡貼這段：

> 以後我們有一個共用交接倉庫 `ai-shared-notes`（私人 GitHub 倉庫），寶焙（Muse）、小焙（ChatGPT）和你共用。開始重要工作前先讀倉庫裡的 `STATUS.md` 和相關專案檔。做完事把進度寫回對應專案檔，在 `handoffs/` 留一則 dated 交接（任務、進度、偏好、踩過的坑），檔名 `YYYY-MM-DD-ClaudeCode-主題.md`，然後 commit 並 push。改別人寫的內容保留原文、只動指定處；有衝突註明不要默默覆蓋。不放密碼和金鑰。品牌名永遠寫「格鬥甜點」。

## 日常怎麼用
- 你不用當橋樑搬內容：跟任何一家聊完重要事項，叫它「寫進共用筆記」；換一家開工，先叫它「先讀共用筆記的 STATUS」。
- 寶焙這邊預設：重要進度變更會同步更新 STATUS 和交接檔。
- 倉庫是私人的，但不要放密碼、API 金鑰、證件號碼；秘密永遠走各家的安全連接。
