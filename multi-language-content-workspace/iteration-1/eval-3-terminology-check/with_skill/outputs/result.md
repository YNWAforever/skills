## zh-TW Terminology Review

### Issues Found

| Dimension | Severity | Key | Current Value | Issue | Correct (zh-TW) |
|-----------|----------|-----|---------------|-------|------------------|
| Cultural Appropriateness | HIGH | `file_menu` | 文件菜單 | Both terms are zh-CN — "文件" (file) should be "檔案", "菜單" (menu) should be "選單" | 檔案選單 |
| Cultural Appropriateness | HIGH | `printer_settings` | 打印機設定 | "打印機" is zh-CN — zh-TW uses "印表機" | 印表機設定 |
| Cultural Appropriateness | MEDIUM | `network_config` | 網絡配置 | "網絡" is non-standard for zh-TW — the standard Taiwan term is "網路". "設定" is also preferred over "配置" for UI config labels. | 網路設定 |
| Cultural Appropriateness | HIGH | `database_connection` | 數據庫連接 | Both terms are zh-CN — "數據庫" (database) should be "資料庫", "連接" (connection) should be "連線" | 資料庫連線 |
| Cultural Appropriateness | HIGH | `software_update` | 軟件更新 | "軟件" is zh-CN — zh-TW uses "軟體" | 軟體更新 |
| Cultural Appropriateness | HIGH | `mouse_sensitivity` | 鼠標靈敏度 | "鼠標" is zh-CN — zh-TW uses "滑鼠" | 滑鼠靈敏度 |
| Cultural Appropriateness | HIGH | `server_address` | 伺服器地址 | "伺服器" (server) is correct zh-TW, but "地址" (address) is zh-CN — zh-TW uses "位址" | 伺服器位址 |
| Cultural Appropriateness | HIGH | `memory_usage` | 內存使用量 | "內存" is zh-CN — zh-TW uses "記憶體" | 記憶體使用量 |

### Verified Correct

| Key | Value | Status |
|-----|-------|--------|
| `settings` | 設定 | CORRECT — "設定" is the standard zh-TW term for settings/config |

### Summary

**8 out of 9 entries contain zh-CN terminology.** Only `settings` ("設定") is correctly in zh-TW.

The most common failure pattern is using the Simplified Chinese noun stem (文件, 打印, 數據, 軟件, 鼠標, 內存) instead of the Taiwan-standard equivalent (檔案, 印表, 資料, 軟體, 滑鼠, 記憶體). Two entries (`file_menu`, `database_connection`) are fully zh-CN with both parts wrong.

**Bottom line:** This file appears to have been machine-translated from zh-CN or directly copied from a zh-CN locale file without applying the zh-TW terminology mappings. All 8 flagged entries should be corrected using the reference table above before this locale file ships.
