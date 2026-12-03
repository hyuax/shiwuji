# 重建须知（换机 / 灾难恢复）

## 环境
- JDK 21、Android SDK build-tools 36.0.0、Flutter 3.47.2 stable
- Gradle 由 `android/gradle/wrapper` 自带（8.14）

## 签名
- 正式密钥 **不在本仓库**（本仓库是公开 fork）：`shiwuji-release.jks` 与 `key.properties` 存放在私有备份仓库
  `hyuax/DevBackup` 的 `keys/shiwuji/`，重建时拷回：
  ```
  copy DevBackup\keys\shiwuji\shiwuji-release.jks  android\app\keystore\shiwuji-release.jks
  copy DevBackup\keys\shiwuji\key.properties       android\key.properties
  ```
- 证书 SHA-256：`A6:DB:52:4D:63:FB:BD:A1:B6:81:5C:20:CA:05:E2:AB:B1:05:41:38:81:0E:DD:8E:0F:0F:08:31:E4:62:BA:94`

## 出包与校验
```powershell
flutter build apk --release
& "$env:ANDROID_HOME\build-tools\36.0.0\apksigner.bat" verify --print-certs build/app/outputs/flutter-apk/app-release.apk
```

## ⚠️ 两个坑
1. `android/app/build.gradle.kts` 里 release 还挂着 `applicationIdSuffix = ".test"`（临时小体积测试包），
   出正式版前必须删掉，否则包名是 `com.shiwuji.shiwuji.test`，装不到正式包上。
2. 2026-12-03 起改用正式签名，手机上的旧包（调试密钥 `0D:03:92:B3:…`）不能覆盖，需先卸载。

全部密钥与指纹汇总见 `hyuax/DevBackup` 的 `MANIFEST.md`。
