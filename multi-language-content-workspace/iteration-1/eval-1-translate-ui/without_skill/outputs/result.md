# UI Error Message Translations

| # | English (en) | 繁體中文 (zh-TW) | 简体中文 (zh-CN) |
|---|-------------|-----------------|-----------------|
| 1 | File not found. Please check the path and try again. | 找不到檔案。請檢查路徑後再試一次。 | 找不到文件。请检查路径后重试。 |
| 2 | Your session has expired. Please log in again. | 您的工作階段已過期。請重新登入。 | 您的会话已过期。请重新登录。 |
| 3 | The server encountered an unexpected error. Please try again later. | 伺服器發生未預期的錯誤。請稍後再試。 | 服务器遇到了意外错误。请稍后再试。 |

---

## Issues & Notes

### 1. "File not found..."

| Severity | Language | Issue |
|----------|----------|-------|
| ⚠️ Low | zh-TW / zh-CN | **"File" vs. "檔案" vs. "文件"** — Both translations are correct for their respective regions. However, if the product is a consumer app (not an OS-level tool), some TW users are accustomed to seeing the English word "file" left untranslated in UI. Confirm with a TW reviewer whether to keep "檔案" or use "file". |

### 2. "Your session has expired..."

| Severity | Language | Issue |
|----------|----------|-------|
| ⚠️ Medium | zh-TW | **"session" → "工作階段"** is the standard Microsoft/IT terminology in Taiwan, but it can feel stiff or unfamiliar in consumer-facing apps. Alternatives to consider: "登入階段" (login session) or simply "連線" (connection). Confirm with a native TW reviewer based on the product's tone. |
| ⚠️ Medium | zh-TW | **"已過期" vs. "已失效"** — "已過期" (expired) is a direct translation and widely understood. "已失效" (became invalid) is sometimes preferred in TW UI for sessions because it sounds slightly more natural. Either is acceptable. |
| ✅ OK | zh-CN | Translation is accurate and natural. "会话" is the standard term for "session" in mainland China. |

### 3. "The server encountered an unexpected error..."

| Severity | Language | Issue |
|----------|----------|-------|
| ⚠️ Low | zh-TW | **"發生" vs. "遇到"** — "發生" means "occurred" and is more passive/system-oriented. "遇到" means "encountered" and is a more direct translation. Both are fine; "發生" is slightly more common in TW error messages. |
| ⚠️ Low | zh-CN | **"遇到了" vs. "发生"** — The translation uses "遇到了" (encountered), which is slightly more conversational. "服务器发生了意外错误" (the server experienced an unexpected error) is an equally valid alternative and may sound slightly more formal/system-like. Either is natural. |
| ✅ OK | Both | **"unexpected error" → "未預期的錯誤" / "意外错误"** — Both are correct regional standards. zh-TW prefers "未預期的" in technical contexts; zh-CN prefers "意外". No issues. |

---

## Summary

All three translations are **accurate and natural** for their respective locales. The flagged items are style/tone preferences rather than errors. The main recommendation is to have a native speaker from each region review the terminology for **#2 (session)** in zh-TW, as that term has the most variance across products.
