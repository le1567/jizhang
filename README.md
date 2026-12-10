# 春节倒计时（Android）

WebView 套壳的节日倒计时 App：界面用前端写，Android 层负责通知提醒、开机自启、分享与震动反馈。

> 仓库现名 `jizhang`（记账）与实际内容不符，建议改名为 `spring-countdown`。

## 应用信息

- 包名 `com.le1567.spring`，应用名「春节倒计时」
- `minSdk 24` / `targetSdk 35`，当前版本 1.3.0（versionCode 4）
- 权限：`VIBRATE`、`POST_NOTIFICATIONS`、`SCHEDULE_EXACT_ALARM`、`RECEIVE_BOOT_COMPLETED`、`WRITE_EXTERNAL_STORAGE`（仅 Android 9 及以下）
- 关闭了 `allowBackup` 与明文流量

## 组件

- `MainActivity` — 唯一 Activity，`singleTask`，接管横竖屏、字体缩放、深色模式等配置变更
- `FestivalReceiver` — 节日提醒广播
- `BootReceiver` — 开机与覆盖安装后重排闹钟
- `ShareProvider` — FileProvider，authority `com.le1567.spring.share`

## 目录

- `android/AndroidManifest.xml` — 组件与权限声明
- `android/java/com/le1567/...` — 套壳代码
- `android/res/` — 图标与主题（多密度 mipmap + values）
- `android/build.sh` — 免 Gradle 的一键构建脚本（aapt2 → javac → d8 → zipalign → apksigner）
- `设计方案-春节倒计时重设计.md` — 交互与视觉改版方案

## 构建

```bash
bash android/build.sh
```

## 已知问题

- **前端源码不在仓库里**。`build.sh` 会拷入 `../spring-festival-countdown.html` 和 `../bgm.mp3` 作为 WebView 资源，但这两份文件当前不在仓库根目录，开箱即构建必定失败。需要把页面和音频补回来，或改成从其他路径读取。
- **签名密码硬编码**。`build.sh` 自动生成密钥时使用固定口令 `springfest`，分发前应改用环境变量传入，并确保密钥库不进仓库。
- 仓库曾提交过 `android/keystore.jks`，已从最新提交移除，但仍留在历史里，详见下方。

## ⚠️ 安全：签名密钥曾提交到公开仓库

`android/keystore.jks` 曾随仓库提交，公开仓库里的签名私钥等同于泄露，任何人都能用它签出可覆盖安装的包。已做的处理和还需做的：

1. ✅ 已从最新提交中删除，并已加入 `android/.gitignore`（`*.jks` / `*.keystore`）
2. ⬜ 用 `keytool -genkeypair` 重新生成密钥库，后续发版一律用新密钥
3. ⬜ 历史提交里仍有记录，需用 `git filter-repo` 或 BFG 清理后强推
4. ⬜ 已在外部分发的旧 APK 无法通过新签名覆盖升级，要么换包名，要么要求用户卸载重装
