# 春节倒计时（Android）

WebView 套壳的节日倒计时 App：界面用前端写，Android 层负责通知提醒、开机自启、分享与震动反馈。

> 仓库现名 `jizhang`（记账）与实际内容不符，建议改名为 `spring-countdown`；根目录的 `工具.html`（工资计算器）是早期遗留，建议迁到工具箱仓。

## 应用信息

- 包名 `com.le1567.spring`，应用名「春节倒计时」
- `minSdk 24` / `targetSdk 35`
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
- `android/build.sh` — 免 Gradle 的一键构建脚本
- `设计方案-春节倒计时重设计.md` — 交互与视觉改版方案
- `工具.html` — 与 App 无关，属工具仓内容

## 构建

```bash
bash android/build.sh
```

## ⚠️ 安全：签名密钥已提交到公开仓库

`android/keystore.jks`（2712 字节）随仓库一并提交了。公开仓库里的签名私钥等同于泄露，任何人都能用它签出可覆盖安装的包。处理顺序：

1. 把 keystore 从仓库移除，私钥只留在本地或密钥管理服务
2. 用 `keytool -genkeypair` 重新生成密钥库，后续发版一律用新密钥
3. 历史提交里仍有记录，需要用 `git filter-repo` 或 BFG 清理后强推
4. 已在外部分发的旧 APK 无法通过新签名覆盖升级，要么换包名，要么要求用户卸载重装
