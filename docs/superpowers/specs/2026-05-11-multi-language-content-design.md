# Multi-Language Content Skill — Design Doc

## Overview

A self-contained technique skill that teaches agents to write, check, verify, and review content across English (EN), Traditional Chinese (zh-TW), and Simplified Chinese (zh-CN). The skill embeds everything inline — workflow, quality checklists, and zh-TW/zh-CN terminology references — in a single SKILL.md under 500 lines.

## Scope

All content types: UI strings, documentation, marketing copy.
All operations: writing, translating, reviewing, checking, verifying.
All three languages: EN, zh-TW, zh-CN.

## Skill Name

`multi-language-content` (letters, numbers, hyphens only; descriptive and scannable)

## Trigger Conditions

The description field tells Claude when to invoke this skill. Triggers include:
- User mentions content in Chinese, Traditional Chinese, Simplified Chinese, or multiple languages
- User asks to write, translate, review, verify, or check text in/from Chinese
- User mentions zh-TW, zh-CN, 繁體中文, 简体中文, locale variants
- User asks about terminology differences between Chinese variants
- Any content task where the output targets Chinese-speaking audiences

## Architecture

```
multi-language-content/
  SKILL.md    # Everything inline (~400 lines)
```

No bundled resources. All reference material (terminology tables, quality checklists) lives inline since it's under 100 lines of reference data.

## Core Workflow (6 Steps)

1. **Detect** — What language is the input in? EN, zh-TW, or zh-CN?
2. **Confirm target** — Ask user which language(s) to output to. Default: same as input if translating, all three if creating new content.
3. **Produce** — Write/translate content into target language(s). Favor natural expression over literal translation.
4. **Self-review** — Run each output through all five quality dimensions (see below).
5. **Cross-check** — Verify consistency across EN/zh-TW/zh-CN variants: same meaning, same completeness, same tone.
6. **Report** — Surface any issues found with specific fixes. Flag the dimension and the fix.

## Five Quality Dimensions

Each dimension has a compact inline checklist the agent runs through:

### 1. Grammatical Correctness
- EN: subject-verb agreement, tense consistency, article usage
- zh-TW/zh-CN: measure word usage, aspect markers, sentence-final particles

### 2. Natural / Idiomatic Phrasing
- Does it read like a native speaker wrote it?
- Avoid translationese — Chinese output that mirrors English word order, overuse of 的, stilted passives
- Watch for: EN passive → unnatural Chinese passive (被 construction overuse)

### 3. Consistency Across Languages
- Same key messages conveyed in all variants
- Same level of detail (no variant shorter/missing information)
- Same tone (formal/casual/technical) maintained

### 4. Cultural Appropriateness
- zh-TW vs zh-CN terminology differences respected (see reference table)
- Regional conventions: date formats, address formats, measurement units
- No zh-CN terms in zh-TW output and vice versa

### 5. Format & Structure Match
- Placeholders (`%s`, `{name}`, `{{variable}}`) preserved exactly
- Markdown/HTML markup intact across variants
- Line breaks, paragraph structure maintained consistently

## zh-TW / zh-CN Terminology Reference (Inline Table)

Common divergences where agents most frequently mix variants:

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
| support | 支援 | 支持 |
| program | 程式 | 程序 |
| blog | 部落格 | 博客 |
| video | 影片 | 视频 |

## When NOT to Use

- Single-language EN-only tasks with no Chinese component
- Non-content tasks (coding, configuration, data processing)
- Tasks where the language is unambiguous and no cross-language checking is needed

## Test Scenarios (for RED-GREEN-REFACTOR)

1. **Translate + check**: "Translate this error message into Traditional and Simplified Chinese and make sure both are correct" — tests detect, produce, self-review, cross-check
2. **Review existing**: "Here are three versions of our homepage copy in EN/zh-TW/zh-CN. Review them for quality and flag issues." — tests all five dimensions
3. **zh-TW/zh-CN mix-up**: Input has zh-CN terminology in a file tagged as zh-TW. Agent should detect and flag the mismatch.
4. **Format preservation**: Input with placeholders (`{username}`, `%d items`). Agent must preserve them across all variants.
5. **New content in all three**: "Write a brief product announcement in English, Traditional Chinese, and Simplified Chinese" — tests writing from scratch

## Acceptance Criteria

- Agent correctly distinguishes zh-TW from zh-CN terminology
- Agent flags terminology mismatches when reviewing
- Agent preserves format placeholders across all variants
- Agent reports quality issues with specific dimension + fix
- Agent asks user for target language before producing output
