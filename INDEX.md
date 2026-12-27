# site-camera-releases 索引

工程相機 App（Site Camera）公開發佈倉庫：僅存放公開下載之固定簽章 APK、更新檢查清單 `version.json`、校驗檔與模擬器驗收截圖（不含原始碼；原始碼位於私人倉庫 [`xixirouxuan/site-camera`](https://github.com/xixirouxuan/site-camera)）。

## 專案狀態總覽（2026-12-27）

| 欄位 | 內容 |
|---|---|
| **狀態** | **進行中**（附屬於 `site-camera` 之發佈倉庫） |
| **最後進度** | 已發佈最新版 **`v0.3.7`（`versionCode = 8`）**（commit [`d5f2589`](https://github.com/xixirouxuan/site-camera-releases/commit/d5f258982cbda7e9b3fa4fb7914b70fe864a6327)，2026-12-27），同步更新 `version.json`、`releases/SHA256SUMS.txt` 與 `screenshots/v0.3.7/viewer_toolbar.png`。 |
| **下一步** | 1. 隨 `site-camera` 第一版後續驗收／改版持續推送新版 APK 與 `version.json`。<br>2. 待 Zeng 裁決是否清理舊版測試 APK（目前 `v0.3.1`～`v0.3.6` 共 6 檔仍留存，佔約 120 MB）以及未來正式發佈簽章金鑰之替換時機。 |
| **等誰裁決** | **Zeng（舊版 APK 保留策略、正式簽章替換時機；並隨 `site-camera` 第一版驗收推進）** |

## 檔案與發佈清單

- [`version.json`](version.json) — App 內靜默更新檢查端點（現行指向 `v0.3.7` / `versionCode = 8`）
- [`README.md`](README.md) — 公開下載連結、`version.json` 格式與隱私離線說明
- [`releases/SHA256SUMS.txt`](releases/SHA256SUMS.txt) — 最新 APK SHA-256 校驗值
- `releases/site-camera-v0.3.7.apk` — **最新固定簽章版 APK**（`versionCode = 8`，約 20.1 MB）
- `releases/site-camera-v0.3.1.apk` ～ `site-camera-v0.3.6.apk` — 歷史測試版 APK（待 Zeng 裁決是否精簡，暫保留以免影響舊版連結）
- `screenshots/v0.3.5/`、`screenshots/v0.3.6/`、`screenshots/v0.3.7/` — 各版 Android 14 模擬器驗收截圖（供 `site-camera` Issue #1 驗收證據連結引用，保留不動）

## Issue 狀態

- 無開啟或未結之 Issue / PR（開發任務統一於私人倉庫 `site-camera` 追蹤）。
