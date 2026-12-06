[English](README.md) · 简体中文

# MindustryAPK —— Mindustry 稳定版预编译安卓包

从 [Mindustry](https://github.com/Anuken/Mindustry) 的 **release tag** 自己编出来的安卓 APK，
给 **[Mindustry 管理器](https://github.com/GXFQE/mindustry-launcher-android)** 用 —— 那个启动器把游戏 APK
当插件加载，所以需要一份能直接导入的稳定版安卓包。

为什么要有这个仓库：官方稳定版 release **不发 APK**（只有 `assets.jar` / `dependencies.jar` /
`Mindustry.jar` / `server-release.jar`）。唯一现成的官方安卓包是 `Anuken/MindustryBuilds` 的每夜 BE ——
它检出的是 `v9` 分支、包名被改成 `io.anuke.mindustry.be`、用 BE 专用签名，不是稳定版。
想要稳定版安卓包，只能从 tag 编，这个仓库做的就是这件事。

## 下载

到 [Releases](../../releases) 里挑想要的版本，下 `Mindustry-<版本>-Android.apk`，同名 `.sha256` 可校验。

这个包**不能直接装进系统**：签名跟官方包不同，覆盖不了系统里已有的官方版本。
正确的用法是把它当导入包交给 [Mindustry 管理器](https://github.com/GXFQE/mindustry-launcher-android)：
主界面「添加游戏」→「导入 APK」，之后在启动器里选槽启动。存档、模组都留在启动器的槽里，
跟系统安装的版本互不影响。

上游发新版后这里会自动跟进（定时构建），不需要谁手动打包、手动上传。

## 签名

- 用本仓库自制、存在仓库 Secrets 里的证书（alias `mdtapk`），**不是官方证书**。
- 包名与官方一致（`io.anuke.mindustry`），但签名不同，所以装不进官方版本、也不能与官方版本互相覆盖。
- 证书一次生成、长期不变；换证书等于换开发者身份，升级链会断。

## 溯源

每个 release 的说明里都写源码 commit sha，APK 字节与它一一对应（`Mindustry-*.apk.sha256` 可校验）。

## 许可

本仓库（构建脚本与文档）按 **GPL-3.0** 发布，见 [`LICENSE`](LICENSE)。
APK 内是 Mindustry 的编译产物，同样按上游 GPL-3.0 分发；源码见上方链接对应 tag。

## 维护

构建流程、签名密钥、定时任务的保活与排错记录，见 [`.github/MAINTAINING.md`](.github/MAINTAINING.md)。
