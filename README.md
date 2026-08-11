# 阿福 — 部署說明

這個資料夾已經是可以直接部署到 Vercel 的完整專案：

```
deploy-project/
├── index.html      ← 前端網頁（阿福 + 回答教練），已改成呼叫 /api/chat
├── api/
│   └── chat.js     ← 後端小程式，負責安全地代打 Anthropic API
└── README.md
```

## 部署步驟（Vercel，全程免費額度內）

1. **申請 API 金鑰**
   到 https://console.anthropic.com → API Keys → 建立一組新的金鑰，複製起來備用。

2. **把這個資料夾放上 GitHub**
   建立一個新的 GitHub repository，把 `deploy-project` 資料夾裡的檔案上傳上去
   （可以用 GitHub 網頁介面直接拖檔案上傳，不需要會 git 指令）。

3. **到 Vercel 匯入專案**
   - 到 https://vercel.com 用 GitHub 帳號登入
   - 點 "Add New" → "Project"，選剛剛那個 repository
   - 在 "Environment Variables" 這一欄，新增一筆：
     - Name: `ANTHROPIC_API_KEY`
     - Value: 貼上步驟 1 拿到的金鑰
   - 按 "Deploy"

4. **等待部署完成**
   幾十秒到幾分鐘後，會拿到一個網址，例如 `https://你的專案名稱.vercel.app`，
   打開就是完整可用的網頁版，手機、電腦都能用。

## 之後要更新內容怎麼辦？

只要修改 `index.html` 或 `api/chat.js`，重新推上 GitHub，
Vercel 會自動偵測並重新部署，不用手動再做一次上面的步驟。

## 費用提醒

現在用的是你自己的 API 金鑰，每次聊天、每次產生建議回答都會依用量計費。
建議到 Anthropic Console 的帳單設定裡，先設一個用量上限，避免忘記關掉或被大量使用時
產生非預期的費用。
