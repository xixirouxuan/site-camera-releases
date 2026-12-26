# 工程相機 App（Site Camera）公開發佈倉庫

本公開倉庫僅用於存放 **工程相機 App（Site Camera）** 之 Android 安裝包（APK）與更新檢查清單 `version.json`，不包含原始碼（原始碼存放於私人開發倉庫）。

## 最新版本下載

- **最新 APK（v0.3.4 / versionCode 5，固定簽章版）**：[下載 site-camera-v0.3.4.apk](https://github.com/xixirouxuan/site-camera-releases/raw/main/releases/site-camera-v0.3.4.apk)
- **校驗檔**：[`releases/SHA256SUMS.txt`](releases/SHA256SUMS.txt)
- **更新檢查端點**：`https://raw.githubusercontent.com/xixirouxuan/site-camera-releases/main/version.json`

## `version.json` 格式說明

```json
{
  "versionCode": 5,
  "versionName": "0.3.4",
  "apkUrl": "https://github.com/xixirouxuan/site-camera-releases/raw/main/releases/site-camera-v0.3.4.apk",
  "sha256": "1419886f65246c5da78ea2b68cff1ce219dd11337800cc13865df71c6d7e58f2",
  "releaseNotes": "版本更新摘要",
  "publishedAt": "2026-12-26T09:57:00Z"
}
```

## 隱私與離線說明

- App 開啟時若手機有連線，僅會單向讀取 `version.json` 檢查有無新版；**絕不上傳任何照片、案名、定位或使用者資料**。
- 無網路或檢查失敗時不跳錯誤、不阻擋，平常維持完整單機拍照與存檔功能。
