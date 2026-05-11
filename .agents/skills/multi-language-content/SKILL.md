---
name: multi-language-content
description: Use when writing, translating, reviewing, checking, or verifying content across English (EN), Traditional Chinese (zh-TW), and Simplified Chinese (zh-CN). Triggers include mentions of Chinese, Traditional Chinese, Simplified Chinese, zh-TW, zh-CN, 繁體中文, 简体中文, locale variants, multi-language content, translation review, terminology checking, or when content targets Chinese-speaking audiences alongside English.
---

# Multi-Language Content

## Overview

A structured workflow for producing and reviewing content across English, Traditional Chinese, and Simplified Chinese. Ensures grammatical correctness, natural phrasing, consistency, cultural appropriateness, and format integrity.

## Core Workflow

When handling multi-language content, follow this sequence:

1. **Detect** — What language is the input in? EN, zh-TW, or zh-CN?
2. **Confirm target** — Ask which language(s) the user wants output in. Never assume.
3. **Produce** — Write or translate. Favor natural expression over literal translation.
4. **Self-review** — Run every output through all five quality dimensions (below).
5. **Cross-check** — Verify consistency across all language variants: same meaning, completeness, tone.
6. **Report** — Present results with issues flagged by dimension, including specific fixes.

## Five Quality Dimensions

Review every piece of content against ALL five. Flag issues with the dimension name and a suggested fix.

### 1. Grammatical Correctness
- EN: subject-verb agreement, tense, articles, prepositions
- zh-TW/zh-CN: measure words, aspect markers (了/著/過), correct use of 的/地/得
- Punctuation: Chinese uses full-width `。` `、` `「」` — not half-width `.` `,` `""`

### 2. Natural / Idiomatic Phrasing
- Does it read like a native speaker wrote it? If it sounds translated, it needs fixing.
- **Translationese red flags:** English word order forced onto Chinese, overuse of 被 (passive), excessive 的 chains, "and" translated as 和 when 且/並且/而 would be better
- zh-TW tends to be slightly more formal/elaborate; zh-CN more direct/compact

### 3. Consistency Across Languages
- Same key messages in all variants — no variant missing information
- Same level of detail and same tone (formal/casual/technical)
- Parallel structure maintained where the source uses it (e.g., three verb phrases → three verb phrases in all languages)

### 4. Cultural Appropriateness
- **zh-TW vs zh-CN terminology must differ.** See reference table below.
- Regional conventions: date formats, address formats, measurement units
- No zh-CN terms in zh-TW output and vice versa — this is the most common mistake

### 5. Format & Structure Match
- Placeholders preserved exactly: `%s`, `{name}`, `{{variable}}`, `%d`
- Markdown/HTML markup intact
- Line breaks and paragraph structure match across all variants

## zh-TW / zh-CN Terminology Reference

| EN | zh-TW | zh-CN |
|---|---|---|
| server | 伺服器 | 服务器 |
| file | 檔案 | 文件 |
| mouse | 滑鼠 | 鼠标 |
| software | 軟體 | 软件 |
| hardware | 硬體 | 硬件 |
| internet | 網際網路 | 互联网 |
| network | 網路 | 网络 |
| database | 資料庫 | 数据库 |
| data | 資料 | 数据 |
| information | 資訊 | 信息 |
| printer | 印表機 | 打印机 |
| screen | 螢幕 | 屏幕 |
| memory | 記憶體 | 内存 |
| byte | 位元組 | 字节 |
| digital | 數位 | 数字 |
| quality | 品質 | 质量 |
| support (verb) | 支援 | 支持 |
| program | 程式 | 程序 |
| video | 影片 | 视频 |
| blog | 部落格 | 博客 |
| default | 預設 | 默认 |
| connection | 連線 | 连接 |
| config/settings | 設定 | 设置 |
| menu | 選單 | 菜单 |
| address | 位址 | 地址 |
| online | 線上 | 在线 |
| cloud computing | 雲端運算 | 云计算 |
| session | 工作階段 | 会话 |

## Output Format

When reporting review results, use this structure:

```
## [Language/Scope]
### Issues Found
| Dimension | Severity | Issue | Fix |
|-----------|----------|-------|-----|

### Summary
[Overall assessment, bottom-line recommendation]
```

## When NOT to Use

- Single-language EN-only tasks with no Chinese component
- Non-content tasks (coding, configuration, data processing)
- Tasks involving languages other than EN, zh-TW, or zh-CN

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Using zh-CN terminology in zh-TW output | Check every noun against the reference table |
| Not asking which language to output in | Always confirm target language before producing |
| Skipping cross-check between variants | After writing all variants, compare them side by side |
| Literal translation preserving English word order | Restructure for natural Chinese syntax |
| Forgetting full-width punctuation in Chinese | Use `。` not `.` in Chinese text |
