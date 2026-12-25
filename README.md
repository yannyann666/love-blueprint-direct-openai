# 愛情藍圖設計計畫｜Gemini 後端串接版

## 本機測試

```bash
npm install
npm run dev
```

## Vercel 上線

1. 上傳整個專案到 GitHub
2. Vercel → Add New Project → 選擇 GitHub repo
3. Settings → Environment Variables 新增：
   - `GEMINI_API_KEY`：你的 Gemini API Key
   - `GEMINI_MODEL`：可不填，預設 `gemini-2.0-flash`（既有程式預設值；部署前確認帳號可用模型，必要時明確設定 GEMINI_MODEL）
4. Deployments → Redeploy

## 重要

API Key 不要寫在 `src/App.jsx`。這個版本已經改成由 `/api/generate.js` 後端代理呼叫 Gemini。
