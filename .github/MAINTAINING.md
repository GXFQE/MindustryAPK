# 维护者说明

这是给维护者看的：定时任务、保活、签名密钥、排错记录。面向使用者的说明在根目录 `README.md`。

## 发布标记

- 每个 release 都与官方口径一致：**正式 release**（`prerelease=false`、`draft=false`），不用 prerelease 通道
  （上游 Anuken/Mindustry 最近 8 个 release 也全是 `prerelease=false`）。
- **Latest 徽章只给版本号最大的那个**：`build.yml` 在 create 前按 `sort -V` 比一遍，
  编的正是最新版才传 `--latest`，补编旧版本传 `--latest=false`（否则补一个 v160.6 会把徽章从 v160.8 抢走）。
- 标题刻意与官方不同：官方是 `Build 160.8`，本仓库是 `Mindustry v160.8 (self-built APK)`，避免被当成官方包。

## 定时任务与保活

- `build.yml` 每 4 小时看一眼上游 release（`cron: 23 */4 * * *`）：找出"比本仓库已有最新版本更新、且还没有 APK"的 tag，
  用 matrix 挨个编（`max-parallel: 1`）。跑空一次只要 ~10 秒。
- ⚠️ **请求频率再高也不会更快**（2026-12-10 实测）：请求每小时的那四天（12-06~12-10）只跑成 9 次，
  间隔 7.0~19.9 小时、平均 12.1 小时（≈ 2 次/天）；更早"每 6 小时"也是同一量级（两天 4 次）。
  说明 GitHub 对 `schedule` 做的是**节流到每天两三次**，不是偶发延迟 ⇒ 于是按 4 小时请求，
  不再堆无用的唤醒，也**别指望"发布后几小时内跟进"**。
  要真正做到小时级，只能加外部触发（`repository_dispatch` + 一个常在线的定时源），代价是一个仓库 token 放在别处 —— 目前不值。
- **保活**：公开仓库 **60 天没有任何活动，scheduled workflow 会被自动停用**
  （状态变成 `disabled_inactivity`，只发一封信，cron 静默失效；跑 cron 本身不算活动）。
  这个仓库平时只有上游发新版才动，所以 `keepalive.yml` 每月 1 号提交一行 `.keepalive` 时间戳
  （提交信息带 `[skip ci]`），提交即重置计时。
- 检查 / 恢复：

  ```bash
  gh api repos/GXFQE/MindustryAPK/actions/workflows --jq '.workflows[] | "\(.path)  \(.state)"'
  gh workflow enable build.yml -R GXFQE/MindustryAPK      # 被停时手动恢复
  gh workflow enable keepalive.yml -R GXFQE/MindustryAPK
  ```

## 校验和

- release 里**只放 APK**（2026-12-10 起不再上传 `.sha256`）。GitHub 给每个资产算好 `digest: sha256:…`，
  REST API 直接返回（`GitHubRelease.Asset.sha256`，v43 起），启动器 / 插件从那里取，不解析单独的文件。
- 手工下载的人一样能用：`gh release view <tag> -R GXFQE/MindustryAPK --json assets`
  或 API `/releases` 里看 `digest`。
- release 说明里仍写大小与 sha256（构建时本地算的），只当参考。

## 签名密钥

- 自制 PKCS12 keystore，alias `mdtapk`，RSA 4096，有效期 10000 天。
  证书 SHA-256：`E7:F1:88:58:76:59:57:83:8F:01:75:9D:D7:41:46:AE:AE:29:44:2A:9F:66:F9:40:9C:EE:5A:3C:33:0A:46:46`
- 仓库 Secrets（`gh secret list -R GXFQE/MindustryAPK` 可核对）：

  | Secret | 说明 |
  |---|---|
  | `APK_KEYSTORE_BASE64` | PKCS12 keystore 的 base64（单行） |
  | `APK_STORE_PASSWORD` | keystore 口令 |
  | `APK_KEY_ALIAS` | 默认 `mdtapk` |
  | `APK_KEY_PASSWORD` | key 口令 |

- 仓库变量 `APK_CERT_SHA256` 会被 build 步骤拿 `apksigner verify --print-certs` 的输出比对，指纹不对就不发 release。
- 私钥与口令**不在仓库里**（历史扫描过 `*.jks` / `keystore-secret` 0 命中）；换证书等于换开发者身份，
  已导入这个自编包的槽要重新"信任并导入"，升级链会断。

## 构建配方（为什么这么钉）

- **JDK 17 + Gradle 8.6**：上游 `v8` 线用 AGP 8.2.2，配 JDK 21/25 或 Gradle 9 会报
  `Cannot mutate the dependencies of configuration ':android:releaseCompileClasspath' after the configuration was resolved`。
- **`-Pbuildversion` 必须去掉 `v` 前缀**（`${TAG#v}`）：带 v 时游戏侧 `Version.build = -1`，主菜单印 `custom build`，
  联机还会判成不同版本。
- **`android/src/main/resources` 里放一个标记文件**：android 模块没有 java resource 时 AGP 不生成
  `merged_java_res/release/base.jar`，R8 会 `NoSuchFileException` 崩掉。
- **Maven 镜像**：`$RUNNER_TEMP/ci-init.gradle` 现写（checkout 会把本仓库的文件换掉），缓解 Maven Central 429。
- **`gh release` / `gh api` 一律带 `-R "${{ github.repository }}"`**：checkout 的是上游仓库，`gh` 会按那个 remote 解析，
  否则发布 403 `Resource not accessible by integration`。
- **`apksigner`** 不在 PATH，从 `$ANDROID_HOME/build-tools/` 取；build-tools 37 的输出是
  `V2 Signer: certificate SHA-256 digest: …`（不是 `Signer #1 …`），提取按这个措辞。
