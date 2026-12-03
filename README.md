# MindustryAPK

从 [Anuken/Mindustry](https://github.com/Anuken/Mindustry) 的 **release tag** 自己编 Android APK。

为什么要有这个仓库：官方稳定版 release **不发 APK**（只有 `assets.jar` / `dependencies.jar` / `Mindustry.jar` / `server-release.jar`），
唯一现成的官方安卓包是 `Anuken/MindustryBuilds` 的每夜 BE —— 它检出的是 `v9` 分支、包名被改成
`io.anuke.mindustry.be`、用 BE 专用签名，不是稳定版。想要稳定版安卓包，只能从 tag 编。

## 用法

```bash
# 编某个 tag（如 v160.8）
gh workflow run build.yml -R GXFQE/MindustryAPK -f tag=v160.8
gh run list -R GXFQE/MindustryAPK --limit 3
gh run watch -R GXFQE/MindustryAPK
```

产物：release `v160.8` 下的 `Mindustry-v160.8-Android.apk` + 同名 `.sha256`；
同时上传成 Actions artifact（60 天）。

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
