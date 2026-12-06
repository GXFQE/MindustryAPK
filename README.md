English · [简体中文](README.zh.md)

# MindustryAPK — prebuilt Android APKs of Mindustry stable releases

Android APKs of [Mindustry](https://github.com/Anuken/Mindustry) built from its **release tags**, made for
**[Mindustry Manager](https://github.com/GXFQE/mindustry-launcher-android)** — a launcher that loads a game
APK as a plug-in, so it needs a stable-version APK that can simply be imported.

Why this repository exists: official stable releases ship **no APK** (only `assets.jar` /
`dependencies.jar` / `Mindustry.jar` / `server-release.jar`). The only official Android package is the
nightly BE build from `Anuken/MindustryBuilds`, and that one checks out the `v9` branch, renames the
package to `io.anuke.mindustry.be` and is signed with a BE-specific key — it is not the stable version.
A stable Android APK can only be built from the tag, which is what happens here.

## Download

Pick a version under [Releases](../../releases) and download `Mindustry-<version>-Android.apk`; the
matching `.sha256` lets you verify it.

This package **cannot be installed into the system**: it is signed with a different key than the
official package, so it cannot overwrite an official install. Use it as an import instead — open
[Mindustry Manager](https://github.com/GXFQE/mindustry-launcher-android), go to **Add game** →
**Import APK**, then launch it from that launcher. Saves and mods stay in the launcher's slots and are
independent of anything installed system-wide.

New upstream versions are picked up automatically (scheduled build); nobody has to package or upload
them by hand.

## Signature

- Signed with a self-made certificate kept in this repository's secrets (alias `mdtapk`) — **not** the
  official certificate.
- The package name matches the official one (`io.anuke.mindustry`), but the signature differs, so it
  cannot be installed over the official app, nor the other way round.
- The certificate is generated once and never rotated; changing it means changing the developer
  identity and breaks the upgrade chain.

## Provenance

Every release notes the commit sha it was built from; the APK bytes correspond to it one-to-one
(verify with `Mindustry-*.apk.sha256`).

## Licence

This repository (build scripts and documentation) is released under **GPL-3.0**, see [`LICENSE`](LICENSE).
The APK contains compiled Mindustry and is therefore distributed under the upstream GPL-3.0 as well;
the sources are the tag linked above.

## Maintenance

Build pipeline, signing keys, scheduled-job keep-alive and the troubleshooting log live in
[`.github/MAINTAINING.md`](.github/MAINTAINING.md).
