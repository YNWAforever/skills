# Multi-Language Content: UI Error Messages

## Input (EN)

1. "File not found. Please check the path and try again."
2. "Your session has expired. Please log in again."
3. "The server encountered an unexpected error. Please try again later."

## Target Languages

- zh-TW (Traditional Chinese)
- zh-CN (Simplified Chinese)

---

## Translations

| # | EN | zh-TW | zh-CN |
|---|-----|-------|-------|
| 1 | File not found. Please check the path and try again. | 找不到檔案。請檢查路徑後再試一次。 | 找不到文件。请检查路径后再试一次。 |
| 2 | Your session has expired. Please log in again. | 您的工作階段已過期。請重新登入。 | 您的会话已过期。请重新登录。 |
| 3 | The server encountered an unexpected error. Please try again later. | 伺服器發生未預期的錯誤。請稍後再試。 | 服务器遇到意外错误。请稍后再试。 |

---

## Review: Five Quality Dimensions

### 1. Grammatical Correctness

| Dimension | Severity | Issue | Fix |
|-----------|----------|-------|-----|
| zh-TW (#3) | Low | "未預期的" is grammatically acceptable but less common in TW tech prose than "非預期的" | Consider: 伺服器發生**非預期的**錯誤 |

All three variants use correct full-width punctuation (`。`), proper aspect markers, and subject-verb structure. No grammatical errors detected.

### 2. Natural / Idiomatic Phrasing

| Dimension | Severity | Issue | Fix |
|-----------|----------|-------|-----|
| zh-TW (#1) | Note | "檢查路徑" (check path) is a faithful translation but "確認路徑" (verify/confirm path) is slightly more idiomatic in TW software UIs | Consider: 找不到檔案。請**確認路徑**後再試一次。 |

The zh-CN translations read naturally and compactly, consistent with the expected more direct style. The zh-TW translations use appropriate elaboration without sounding like translationese.

### 3. Consistency Across Languages

No issues. All three messages convey identical meaning across all language variants. The same two-sentence structure (error description + suggested action) is preserved in every row. Tone is uniformly courteous with 請/请 in each imperative clause.

### 4. Cultural Appropriateness

No issues. Regional terminology is applied correctly throughout:

| EN | zh-TW | zh-CN |
|----|-------|-------|
| file | 檔案 | 文件 |
| session | 工作階段 | 会话 |
| server | 伺服器 | 服务器 |

No zh-CN terms leak into zh-TW output and vice versa. The zh-TW translations use slightly more formal register (您, 稍後, 發生) matching regional expectations, while zh-CN uses the natural compact equivalents (您, 稍后, 遇到).

### 5. Format & Structure Match

No issues. No placeholders in the source to preserve. Periods are full-width (`。`) in Chinese and half-width (`.`) in English. Each message retains its two-sentence, period-terminated structure.

---

## Cross-Check Summary

| Check | Result |
|-------|--------|
| Same meaning in all variants | Pass |
| Same level of detail | Pass |
| Same tone (formal/courteous) | Pass |
| No regional terminology mix-ups | Pass |
| Format integrity | Pass |

## Overall Assessment

All three messages are accurately and naturally translated. Two minor, low-severity observations are noted for the zh-TW variants (#1 wording choice, #3 phrasing variant). Neither is a blocking issue — both translations are already production-quality as-is. If the team prefers maximum idiomatic alignment with typical TW software UI conventions, apply the two suggested refinements.
