# Office Brew · 返工嘆英文 (iOS Full-Screen PWA)

每日 10 連抽辦公室生字盲盒 ＋ 45 封實戰 Email 句子例子庫 ＋ 4 款句子小遊戲，支援 **iPhone Safari 加入主畫面全螢幕離線使用**，並內置開 App 自動同步 `latest.json`。

## 檔案清單
- `index.html` — 完整單檔全螢幕 iOS PWA（內置 Day 1–14 共 140 個辦公室生字、45 封實戰 Email、32 條排雷題、26 條情境題，加上啟動自動 `fetch('./latest.json?t=' + Date.now())` 與手動貼上 Gemini 更新後備）
- `manifest.json` — PWA 清單（standalone 全螢幕模式）
- `sw.js` — 離線快取 Service Worker（強制對 `latest.json` 走最新網絡請求，絕不快取舊資料）
- `apple-touch-icon.png`（180×180）、`icon-192.png`（192×192）、`icon-512.png`（512×512）
- `latest.json` — 雲端每日最新題庫（已預載 **Day 15：💼 報價與議價技巧**，之後每日將 Gemini 生成嘅 JSON 直接覆寫此檔即可全自動同步去你部 iPhone！）

## iPhone 安裝步驟
1. 用 **iPhone Safari** 打開 GitHub Pages 公開網址。
2. 點擊底部 **分享按鈕（向上箭嘴）** → **「加入主畫面（Add to Home Screen）」** → **「新增」**。
3. 之後直接喺桌面點擊 **Office Brew** 咖啡杯圖示，即以全螢幕原生 App 質感啟動並支援離線溫習！

## 點樣每日自動同步新一日去 iPhone？
每日將 Gemini 生成嘅最新一日 JSON 直接貼落本 Repo 根目錄嘅 `latest.json` 並 Commit（可於 GitHub 網頁版直接點 `latest.json` → 鉛筆編輯 → Commit changes）。下次你喺 iPhone 一開 App，就會自動 `fetch('./latest.json?t=' + Date.now())`，偵測到 `day` 比現有大即自動寫入本機並跳去最新一日！
