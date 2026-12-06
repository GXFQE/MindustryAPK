# MindustryAPK

从 [Anuken/Mindustry](https://github.com/Anuken/Mindustry) 的 **release tag** 自己编 Android APK。

为什么要有这个仓库：官方稳定版 release **不发 APK**（只有 `assets.jar` / `dependencies.jar` / `Mindustry.jar` / `server-release.jar`），
唯一现成的官方安卓包是 `Anuken/MindustryBuilds` 的每夜 BE —— 它检出的是 `v9` 分支、包名被改成
`io.anuke.mindustry.be`、用 BE 专用签名，不是稳定版。想要稳定版安卓包，只能从 tag 编。

## 用法

**自动**：每小时检查一次上游 release（cron `23 * * * *`），发现比本仓库已有最新版本更新、
且还没有 APK 的 tag，就自动编、自动发 release。不用手动操作。

**手动**（补编旧版本 / 强制重编）：

```bash
# 留空 tag = 让脚本自己找上游新版本（等同定时任务那一次）
gh workflow run build.yml -R GXFQE/MindustryAPK

# 指定 tag
gh workflow run build.yml -R GXFQE/MindustryAPK -f tag=v160.8

# 只出 artifact、不发 release
gh workflow run build.yml -R GXFQE/MindustryAPK -f tag=v160.8 -f create_release=false

gh run list -R GXFQE/MindustryAPK --limit 3
gh run watch -R GXFQE/MindustryAPK
```

产物：release `<tag>` 下的 `Mindustry-<tag>-Android.apk` + 同名 `.sha256`；
同时上传成 Actions artifact（60 天）。APK 丢了但 release 还在时，下一轮会自动重编补上。

## 保活

GitHub 有一条容易踩的规则：**公开仓库 60 天没有任何活动，scheduled workflow 会被自动停用**
（workflow 状态变成 `disabled_inactivity`，cron 从此不再触发，只会给你发一封信）。
这个仓库平时只有上游发新版才动，上游可能几个月不发 ⇒ `keepalive.yml` 每月 1 号提交一次 `.keepalive`
（内容是一行时间戳，提交信息带 `[skip ci]`），提交本身就重置 60 天计时。

要确认没被停：`gh api repos/GXFQE/MindustryAPK/actions/workflows --jq '.workflows[].state'`，
两条都应是 `active`；若出现 `disabled_inactivity`，`gh workflow enable build.yml -R GXFQE/MindustryAPK` 手动恢复。


## 签名

- 用本仓库 Secrets 里的自制证书（alias `mdtapk`），**不是官方证书**。
- 包名保持 `io.anuke.mindustry`（与官方一致）。因为签名不同，这种包**装不进系统的官方版本**，
  只能在启动器里当"导入的 APK"跑 —— 那正是本工程的用法。
- 证书一次生成、长期不变；换证书等于换开发者身份，升级链会断。

需要的 Secrets：

| Secret | 说明 |
|---|---|
| `APK_KEYSTORE_BASE64` | PKCS12 keystore 的 base64（单行） |
| `APK_STORE_PASSWORD` | keystore 口令 |
| `APK_KEY_ALIAS` | 默认 `mdtapk` |
| `APK_KEY_PASSWORD` | key 口令 |

## 溯源

每个 release 的说明里都写源码 commit sha，APK 字节与它一一对应（`Mindustry-*.apk.sha256` 可校验）。

## 许可

APK 内是 Mindustry 的编译产物，按上游 GPL-3.0 分发；本仓库只有构建脚本。
源码见上方链接对应 tag。
