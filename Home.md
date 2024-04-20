# Welcome to ESP32 Wake On Wan Wiki

## Project Usage
如果想在外頭達成網路喚醒(Wake on lan)，那勢必要先想辦法進入家中的區域網路。如果選擇將路由器管理介面掛到外網顯然不是個安全的做法，即使掛上去了，也需要路由器支援ARP(Addresses Resolution Protocol)來記憶關機裝置IP所對應之到的MAC位址，和自帶Wol功能來發送封包。而這項專案可以繞過這些限制，讓你在喚醒電腦時有更輕鬆、優雅的體驗。

## How it works
透過ESP32架設網頁伺服器公布到外網來就收網路喚醒的請求，再由ESP32發送魔術封包來補足路由器的ARP、Wol功能的缺失。

## Dynamic Security
Features:
1. 與一般Session 加密不同，本加密協議可以避免 Session ID 洩漏時有心人士可從不同IP登入。
2. 由於微處理機不容易實現時效性Cookie 所以每次重啟微處理機時，會自動登出所有裝置。
3. 適合用於記憶體空間小到靠北的主機，例如ESP32

技術核心：
1. 加密方式：AES-256 (美國聯邦政府採用的一種區塊加密標準)加密協議。
2. 原文格式：使用者名稱:使用者密碼:登入IP
3. AES-256金鑰：每次重啟時重新隨機生成
4. 不會將任何Session ID 存入記憶體，節省空間也保障安全

運作流程：
1. 伺服器開啟時設定隨機的AES 金鑰
2. 主機連入時提取Client IP
3. 以”使用者名稱：密碼：IP” 格式合併字串
4. 及時使用AES 加密計算Session ID 並驗證