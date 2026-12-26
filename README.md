# Cyanide-iOS27

基于 [kolbicz/Cyanide](https://github.com/kolbicz/Cyanide) 的 iOS 27 适配分支：保留 Cyanide 的 tweak runner / Installer / RemoteCall 上层，把内核读写后端从 **DarkSword**（CVE-2025-43510 / CVE-2025-43520）替换为 **Terminus**（苹果神经网络引擎 ANE HWX 解析器漏洞，Revealer Project）。

> **重要**：这是源码级适配，尚未在真机完成完整验证。Terminus 只提供内核读/写原语（KRW），**不是完整越狱**，不包含 SPTM 绕过、bootstrap 或包管理器集成。

## 支持范围

| 系统版本 | 后端 | 状态 |
|---|---|---|
| iOS/iPadOS 17.0 – 18.7.1 | DarkSword（上游原样保留） | 沿用上游 |
| iOS/iPadOS 26.0 – 26.0.1 | DarkSword（上游原样保留） | 沿用上游 |
| **iOS/iPadOS 27.0 – 27.2.1** | **Terminus（ANE）** | **本适配新增，仅精确机型/build** |
| iOS/iPadOS 27.3 及以上 | — | ❌ Apple 已修复 ANE 解析器漏洞，直接拒绝 |

### iOS 27 精确 profile 列表

Terminus 的支持绑定「精确机型 + 系统 build」，不是按 iOS 大版本通用。当前内置 profile 见 [`Cyanide/terminus/device_profiles`](Cyanide/terminus/device_profiles/)：

| 机型 | build | 对应系统 |
|---|---|---|
| `iPhone12,1`（iPhone 11） | `24B156` / `24C65` | iOS 27.2.1 / 27.3 beta* |
| `iPhone12,3`（iPhone 11 Pro） | `24B156` | iOS 27.2.1 |
| `iPhone12,8`（iPhone SE 2） | `24B156` | iOS 27.2.1 |
| `iPhone18,1`（iPhone 17 Pro） | `24A446` | iOS 27.0.1 |
| `iPhone18,2`（iPhone 17 Pro Max） | `24A446` | iOS 27.0.1 |
| `iPhone19,2`（iPhone 18 Pro） | `24A446` | iOS 27.0.1 |
| `iPhone19,4`（iPhone Duo） | `24A94425` / `24C65` | iOS 27.1 / 27.3 beta* |

\* `24C65` 为 27.3 beta build；上游 Terminus 说明漏洞已在 iOS 27.3 beta 1（`24C5037i`）修复，使用前请确认该 profile 是否仍可用。**其余未知机型/build 组合会在 ANE 初始化前直接失败**，不会自动适配。

## 本适配做了什么

1. **内置 Terminus 内核层**：`Cyanide/terminus/` 收录上游 Terminus 的 `sources/krw`、`sources/kaslr`、`third_party/libgrabkernel2`、`third_party/partial`、`resources/*.hwx` 和 `device_profiles/*.json`；为避免与 Cyanide 的 `krw.h`/`krw.m` 及 Xcode headermap 冲突，改名为 `terminus_krw.h`/`terminus_krw.m`。
2. **新增桥接层**：`Cyanide/kexploit/terminus_bridge.{h,m}` 把 `krw_init` / `krw_kreadbuf` / `krw_kwritebuf` / `krw_info` / `krw_deinit` 映射到 Cyanide 的 `early_kread*` / `early_kwrite*`，并按每块 ≤8 字节、不跨 16 KiB 内核页切分；KASLR 由 Terminus 自行恢复并写入 `g_kernel_base` / `g_kernel_slide`。
3. **版本与机型门禁**：`offsets.m`、`SettingsViewController.m` 放行 27.0–27.2.1，并让 iOS 27 跳过 DarkSword 时代的 MIE 机型拒绝（iPhone18,x / iPad17,x+），因为 ANE 路径不受 MIE 阻挡。
4. **DarkSword 状态机隔离**：`kexploit_opa334.m` 在 iOS 27 上将 park / detach / reattach / defunct-immune 等 ICMPv6 socket 专用接口改为安全空操作，避免上层状态机误判。
5. **工程配置**：`Cyanide.xcodeproj/project.pbxproj` 补充 Terminus 头文件搜索路径；利用 Xcode 16+ 文件系统同步组，新增源码与 `.hwx`/`.json` 资源自动纳入 target。

## 构建

需要 **macOS + Xcode**（需包含 `iphoneos27.*` SDK；无法在 Linux 环境编译 iOS IPA）：

```sh
SDK=iphoneos27.0 ARCHS=arm64e ./build.sh
```

产物：`build/Cyanide.ipa`（无签名，需自行签名侧载）。原版构建方式见 [README.upstream.md](README.upstream.md)。

## 已知限制与待验证项

- **非完整越狱**：Terminus 只是内核 R/W；A14 及更新机型仍需要独立的 SPTM bypass 才能实现传统越狱，本项目不提供。
- **偏移未真机验证**：`offsets_init()` 沿用上游按版本扫描的内核结构偏移，iOS 27 的结构变化可能导致上层 tweak 失效。需在对应 profile 真机上逐项核对 `offsets.h` 中的偏移与 RemoteCall 路径。
- **写入约束**：Terminus 单次公开写入上限 1 MiB、单次 socket 访问 ≤8 字节且限于单个 16 KiB 内核页；`krw_init` 首次运行需要联网从 Apple 固件 CDN 下载精确 build 的 kernelcache（或内置 `kernelcache.<profile>` 离线文件）。
- **重启失效**：与上游 Cyanide 一致，内存级 tweak 在 respring 后失效；Terminus 会话不跨重启保留。
- 请勿安装来路不明的「Terminus / Cyanide iOS 27」IPA，只使用官方源码自行构建。

## 致谢与许可

- 上游 Cyanide：[@zeroxjf](https://github.com/zeroxjf)、[kolbicz/Cyanide](https://github.com/kolbicz/Cyanide)，以及其 README 中列出的全部贡献者（opa334、wh1te4ever、rooootdev 等）。
- Terminus：[Revealer Project](https://github.com/Revealer-team/Terminus) — 0xjohnny、@ecc521、forcequit、htrowii、weezerOSINT。
- 本项目延续 **AGPL-3.0**（Cyanide）并包含 **GPL-3.0**（Terminus，带 Dopamine 例外）代码；详见 `LICENSE` 与 `Cyanide/terminus/LICENSE.txt`。
