# WordCards 英文單字卡系統

## 專案介紹

WordCards 是使用 C# Windows Forms 開發的英文單字學習系統。

本系統可載入單字資料檔，顯示英文單字、音標與中文解釋，並搭配發音音檔播放功能，幫助使用者進行英文單字記憶與複習。

---

## 開發環境

* Visual Studio 2022
* .NET Framework
* C#
* Windows Forms
* Windows Media Player Library (WMPLib)

---

## 系統功能

### 1. 載入單字資料

程式啟動時自動讀取：

```text
WordCards.txt
```

並將所有單字載入播放清單。

### 2. 顯示單字資訊

可顯示：

* 英文單字
* 音標
* 中文解釋

### 3. 發音播放

當選擇單字時：

* 自動播放對應發音檔
* 使用 Windows Media Player 播放音訊

### 4. 自動播放模式

按下 Play 按鈕：

* 自動依序播放單字
* 自動切換到下一個單字
* 循環播放整份單字表

再次按下 Stop：

* 停止自動播放

### 5. 鍵盤快捷鍵

| 按鍵    | 功能       |
| ----- | -------- |
| Enter | 下一個單字    |
| Space | 重複播放目前單字 |

### 6. 編輯單字

雙擊單字清單：

* 開啟編輯視窗
* 修改單字內容
* 儲存後自動更新資料檔

---

## 專案架構

```text
WordCards
│
├── frmWordCards.cs
├── frmEditWord.cs
├── WordCollection.cs
├── WordItem.cs
│
├── WordCards.txt
│
├── Sounds
│   ├── apple.mp3
│   ├── banana.mp3
│   ├── book.mp3
│   └── ...
│
└── README.md
```

---

## 執行方式

1. 開啟 Visual Studio。
2. 載入 WordCards 專案。
3. 確認專案目錄包含：

```text
WordCards.txt
```

以及音效檔資料夾。

4. 按下：

```text
Ctrl + F5
```

執行程式。

---

## 使用說明

### 手動學習模式

1. 點選單字。
2. 系統顯示單字資訊。
3. 自動播放發音。

### 自動學習模式

1. 按下 Play。
2. 系統依序播放所有單字。
3. 按下 Stop 結束播放。

---

## 遇到的問題與解決方式

解決方式：

確認音檔名稱與資料路徑設定正確。

### 單字無法播放

問題：

Windows Media Player 無法正常播放。

解決方式：

確認電腦已安裝 Windows Media Player 元件。

---

## 學習心得

透過本專案學習到：

* Windows Forms 視窗程式設計
* 事件驅動(Event Driven)程式設計
* ListBox 控制項操作
* Timer 定時器應用
* 檔案讀寫(File I/O)
* Windows Media Player 音效播放
* 物件導向程式設計(OOP)

本專案讓我更加熟悉 C# GUI 程式開發流程，也了解如何將資料檔、音效檔與介面整合成完整的學習系統。

---


學期：114學年度
