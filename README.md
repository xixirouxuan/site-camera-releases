# 工程相機 App（Site Camera）公開發佈倉庫

本公開倉庫僅用於存放 **工程相機 App（Site Camera）** 之 Android 安裝包（APK）與更新檢查清單 `version.json`，不包含原始碼（原始碼存放於私人開發倉庫）。

## 最新版本下載

- **最新 APK（v0.3.6 / versionCode 7，固定簽章版）**：[下載 site-camera-v0.3.6.apk](https://github.com/xixirouxuan/site-camera-releases/raw/main/releases/site-camera-v0.3.6.apk)
- **校驗檔**：[`releases/SHA256SUMS.txt`](releases/SHA256SUMS.txt)
- **更新檢查端點**：`https://raw.githubusercontent.com/xixirouxuan/site-camera-releases/main/version.json`

## `version.json` 格式說明

```json
{
  "versionCode": 7,
  "versionName": "0.3.6",
  "apkUrl": "https://github.com/xixirouxuan/site-camera-releases/raw/main/releases/site-camera-v0.3.6.apk",
  "sha256": "a3937476643eaf6a9a023844cae6d36683c656a455ecb31b92be0e455bc4fe69",
  "releaseNotes": "版本更新摘要",
  "publishedAt": "2026-12-26T13:12:00Z"
}
```

## 隱私與離線說明

- App 開啟時若手機有連線，僅會單向讀取 `version.json` 檢查有無新版；**絕不上傳任何照片、案名、定位或使用者資料**。
- 無網路或檢查失敗時不跳錯誤、不阻擋，平常維持完整單機拍照與存檔功能。
