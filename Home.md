## Introduction
This project uses ESP32 to setup a web server and handle WOL request from browsers. \
The main purpose is to make up for the routers that doesn't have ``wake on lan`` or ``arp keep alive`` functions. \
Last but not least, uses ESP32 to handle web server is a very low power method. So you won't need to worry about the pricey bills.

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