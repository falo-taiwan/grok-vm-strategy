# Grok 為何要佈局各種 VM？
## 從 AI 大腦，到數位世界的工作環境

**[Force Cheng](https://force.formosa-ai.com/)｜[Falo](https://formosa-ai.com/) x Force Cheng 2026/12**

我曾低估了 Grok。

以前我看各家的 AI 產品，首先關注的是模型的智慧、記憶、推理與 Agent 能力。但最近，當我看到 Grok 開始佈局 Linux、Windows、macOS，以及 Android 和 iOS 的開發測試環境時，我的注意力轉向了另一件事。

**一家做 AI 的公司，為什麼要替 AI 準備這麼多種電腦？**

如果只著眼於協助工程師寫程式，其實很好理解。但我更感興趣的是，當 AI 不只會寫程式，還能在不同作業環境中操作軟體、完成工作、驗證成果時，它的應用邊界究竟會擴大到什麼程度？

這是我想和大家分享的個人觀察。

## 一、從官方公布的事實談起

2026 年 12 月 17 日，[Grok Build 官方公告](https://grok.com/news/grok-build-adds-mac-vms) 說明 macOS 雲端 Agent 進入 Beta，Linux 環境增加 Android 模擬器支援。配合既有 Windows VM，專案的協調 Agent 可以把工作分配給多種作業環境，並產出可供審閱的程式修改與測試紀錄。

- Linux：適合網頁、後端、資料處理，也能執行 Android 模擬器。
- [Windows](https://docs.grok.com/build/agents-window/cloud-agent/windows)：可建置、測試 Windows 軟體，並操作桌面應用。
- [macOS](https://docs.grok.com/build/agents-window/cloud-agent/macos)：可使用 Xcode 與 iOS Simulator 開發、測試 Apple 生態系的應用。

也就是說，一個人可以從手機交付任務，由不同的雲端 Agent 分工處理。這裡的 Android 是模擬器，iOS 是 Simulator，並不等同擁有真實手機，也不是每種裝置都可以無限制使用。

官方目前著眼的是跨平台軟體開發；接下來則是我的推想。

## 二、AI 真正需要的，可能不只是大腦

想像我們聘請一位很聰明的員工，卻不給他電腦、工作場所、資料與工具。他知道很多事情，但不見得能完成多少工作。

AI 也一樣。

模型的能力是一回事，作業環境能不能讓它讀取資料、操作軟體、使用專業工具，又是另外一回事。許多時候，限制 AI 能力的不是大腦，而是環境。

例如：會計人員的工作往往在 Windows 軟體與試算表；影音人員需要編解碼、檔案處理、影像工具；行動 APP 測試需要對應的系統。再好的語言模型，如果沒有合適的環境，也無法真正完成這些任務。

我看到的戰略意義是：

**當 AI 擁有不同的作業環境，就不必等待所有傳統軟體都改寫成 AI 原生軟體，才有機會參與工作。**

Grok Build 的跨系統布局，讓我們看到這種可能性。另一個方向是 [Grok Bot](https://docs.grok.com/grok-bot/computer-and-apps)，官方說明它能在雲端電腦中運用工具與連接的服務。兩者並非已證明互通的單一系統，但它們讓我開始思考：未來 AI 的競爭，會不會從模型競爭延伸到「數位工作環境與服務入口」的競爭？

## 三、400 台機器人給我的另一個啟發

12 月 22 日，Figure AI 公布了名為 [The Loop](https://www.figure.ai/news/introducing-the-loop-real-world-reinforcement-learning-at-fleet-scale) 的研究設施。400 台人形機器人在模擬家庭的洗碗與裝載洗碗機情境中工作，每五分鐘集中上傳成功與失敗的經驗；研究團隊利用資料微調模型，再將更新的策略部署回機器人隊伍。

對我來說，這個消息最值得思考的，不是機器人能不能洗碗。

而是一台機器人學到的經驗，有機會讓其他機器人也受益。當隊伍擴大，能累積與共享的經驗也會擴大。

那麼，回到我們每天在操作的數位世界呢？

我們不一定要重新訓練一個 AI 模型。當一個 AI 工作台已經具備可靠的 OCR 程式、作業規則、專業工具、知識索引、測試與驗收流程，我們可以把這些可重建的能力封裝起來，供下一個工作台使用。

**這就像複製數位機器人的作業能力。**

Figure 的研究是真實世界的模型學習；VM 的重建與複製是數位環境、工具及工作方法的傳承。技術並不相同，但兩者都提醒我們：不要讓寶貴的經驗只停留在一個工作者身上。

## 四、第四種 AI 運用方式：AVO 與 AVP

在上一篇[《還記得網咖時代嗎？AI 網咖》](https://ai-cafe.formosa-ai.com/)中，我提出 FALO 對 AI 運用方式的四種分類：

1. APP + API Key：既有或自建 APP 呼叫 AI 模型。
2. Agent：AI 直接承接任務。
3. Agent 操作 APP：AI 在授權範圍內操作既有軟體。**FALO 領先運用**
4. AVO／AVP：讓 AI 擁有具備專業套件、獨立空間及可重建配置的工作環境。**FALO 領先運用**

我把第四種再區分為兩個層次：

- **AVO（AI VM OS）**：整體 AI 作業空間，協調不同任務、工作台、身份與資源。
- **AVP（AI VM APP）**：具備獨立作業環境的專業 AI 工作台，例如 OCR、影音、稽核資料整理、APP 測試。

這兩個名稱是我們在 FALO 的觀念定錨，並非 Grok 或 Figure 的官方產品名稱。AVO 也不是要重新開發一套作業系統核心。

和傳統 Plug-in 相比，這個工作台不只是把一項能力掛在 AI 身上；我們也能依工作需求設計工具鏈、配置、資料範圍及驗收方式。能用既有程式做的事情，就不一定每次都讓 LLM 處理。

## 五、從一個人的工作台，到一家企業的工作環境

試想，如果我們在手機上提出一個需求，AI 可以依照任務選擇合適的工作台。OCR 工作交給 OCR，Windows 軟體測試交給 Windows，影音處理交給影音工具環境，最後再由主要 AI 整理成果、交給人判斷。

工作的每個環節，都不必發生在同一部電腦上。

GitHub 可以保存正式程式碼、版本、配置與測試，作為專案真相；Google Drive 可以作為 Repo 備援，存放大型或受限資料並運用 Google 權限管理。雲端 VM 可以按需要啟用，工作完成後保留成果，再視需要釋放或重建環境。

當然，這不代表環境可以任意複製。權限、機密、授權軟體、模型額度、成本及備援都必須個別管理。好用的 AI 並不表示企業就能省略資安、審核與管理。

但它讓我看到一個更大的可能性：未來的終端設備可以很乾淨，真正的工作能力存在於可以調度、重建與持續改善的作業環境。

## 六、2027 年，我更關注 AI 的工作能力

我不認為每一家 AI 公司一定會走向同一種模式，也不能從產品公告斷言 Grok 的長期戰略。但是，從它現在對多種 VM 作業環境的投入，我認為值得把視野放得比「寫程式的 AI」更遠一些。

未來評估 AI，我們可以多問幾個問題：

- 它在哪些環境中能完成哪些工作？
- 如何讓一個工作台的經驗傳承給其他工作台？
- 如果更換 AI、電腦或作業系統，重要知識與工作能力能否保留？
- 能否在合理成本、安全邊界及人工治理下，長期運行？

模型很重要，但架構、工作方法、環境與責任邊界也很重要。

**一個大腦，能有很多雙手；一個人，能調度許多有專業能力的工作台。**

這是我對 2027 年 AI 發展的一個觀察，也是在 FALO 想持續與夥伴探討的方向。

心動不如馬上行動，歡迎交流：[force@falo.tw](mailto:force@falo.tw)

---

<img src="FALO-clover-formal-v1.svg" width="48" alt="FALO 四葉草 Logo"> **Falo x Force Cheng 2026/12**

本文為 Force 個人觀點。產品功能依 2026/12/24 查閱的官方資料，實際適用方案、限制及能力需視當時產品與實測而定。

**原始參考資料：** [Grok Build 公告（2026/12/17）](https://grok.com/news/grok-build-adds-mac-vms)｜[Windows Cloud Agents](https://docs.grok.com/build/agents-window/cloud-agent/windows)｜[macOS Cloud Agents](https://docs.grok.com/build/agents-window/cloud-agent/macos)｜[Grok Bot 說明](https://docs.grok.com/grok-bot/computer-and-apps)｜[Figure AI The Loop（2026/12/22）](https://www.figure.ai/news/introducing-the-loop-real-world-reinforcement-learning-at-fleet-scale)｜[第一篇 AI 網咖](https://ai-cafe.formosa-ai.com/)

[閱讀圖文 HTML](https://force-taiwan.github.io/grok-vm-strategy/)
