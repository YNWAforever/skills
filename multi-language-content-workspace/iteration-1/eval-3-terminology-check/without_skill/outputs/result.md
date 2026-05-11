# Traditional Chinese (zh-TW) Terminology Audit

## Key: ✅ Correct | ❌ Incorrect (zh-CN terms used) | ⚠️ Questionable

---

| # | Key | Current Value | Status | Issue | Corrected zh-TW |
|---|-----|---------------|--------|-------|-----------------|
| 1 | `settings` | 設定 | ✅ | — | (no change needed) |
| 2 | `file_menu` | 文件菜單 | ❌ | `文件` is zh-CN for "file" (zh-TW: 檔案); `菜單` is zh-CN for "menu" in software (zh-TW: 選單) | **檔案選單** |
| 3 | `printer_settings` | 打印機設定 | ❌ | `打印機` is zh-CN for "printer" (zh-TW: 印表機) | **印表機設定** |
| 4 | `network_config` | 網絡配置 | ❌ | `網絡` is zh-CN for "network" (zh-TW: 網路); `配置` is zh-CN for "config" (zh-TW prefers 設定 or 組態) | **網路設定** (or 網路組態 in very formal IT docs) |
| 5 | `database_connection` | 數據庫連接 | ❌ | `數據庫` is zh-CN for "database" (zh-TW: 資料庫); `連接` is zh-CN for "connection" (zh-TW: 連線) | **資料庫連線** |
| 6 | `software_update` | 軟件更新 | ❌ | `軟件` is zh-CN for "software" (zh-TW: 軟體) | **軟體更新** |
| 7 | `mouse_sensitivity` | 鼠標靈敏度 | ❌ | `鼠標` is zh-CN for "mouse" (zh-TW: 滑鼠); `靈敏度` is fine in both | **滑鼠靈敏度** |
| 8 | `server_address` | 伺服器地址 | ⚠️ | `伺服器` is correct zh-TW (zh-CN: 服務器); `地址` is acceptable but `位址` is more idiomatic in Taiwanese IT usage for addresses (IP, server, etc.) | **伺服器位址** (recommended) or keep `伺服器地址` (still understandable) |

---

## Summary

- **7 entries** need correction (6 definite ❌ + 1 questionable ⚠️)
- **1 entry** (`settings → 設定`) is already correct
- Common zh-CN→zh-TW patterns identified:
  - 文件 (zh-CN) → 檔案 (zh-TW)
  - 菜單 (zh-CN) → 選單 (zh-TW)
  - 打印 (zh-CN) → 列印/印表 (zh-TW)
  - 網絡 (zh-CN) → 網路 (zh-TW)
  - 數據 (zh-CN) → 資料 (zh-TW)
  - 連接 (zh-CN) → 連線 (zh-TW)
  - 軟件 (zh-CN) → 軟體 (zh-TW)
  - 鼠標 (zh-CN) → 滑鼠 (zh-TW)

## Corrected JSON

```json
{
  "settings": "設定",
  "file_menu": "檔案選單",
  "printer_settings": "印表機設定",
  "network_config": "網路設定",
  "database_connection": "資料庫連線",
  "software_update": "軟體更新",
  "mouse_sensitivity": "滑鼠靈敏度",
  "server_address": "伺服器位址"
}
```
