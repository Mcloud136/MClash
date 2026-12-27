# MClash

MClash 的**发布仓库**：仅存放编译产物、更新清单与版本说明，源码不在本仓库。

## 下载

前往 [Releases](https://github.com/Mcloud136/MClash/releases)（镜像：[Gitee Releases](https://gitee.com/wxbns/Mclash/releases)）下载。推荐使用**最新版本**，或直接使用应用内自动更新。

### 最新版本：v2.0.0-beta.10（2026-12-27）

| 文件 | 大小 | SHA256 |
|---|---|---|
| `MClash-2.0.0-beta.10-windows-amd64-setup.exe` | 29,600,456 B | `b125d3ba8349f6db30708db3baf8b1728de6be72a7bbdc14e2c9dda8040f36d3` |
| `SHA256SUMS` | 111 B | `47c4f518c6a7620e7b77c3ff84650fc473e98fe98128d6aa41b9003703363a8d` |
| `latest.json` | 767 B | `656b41630e5c9d21112a2bfffa0e245145ca644fb15314444c7a96ad467c4cf1` |

下载地址（两处资产同名同字节）：

- GitHub：`https://github.com/Mcloud136/MClash/releases/download/v2.0.0-beta.10/`
- Gitee：`https://gitee.com/wxbns/Mclash/releases/download/v2.0.0-beta.10/`

### 历史版本

| 版本 | 发布日期 | 安装包大小 | 安装包 SHA256 |
|---|---|---|---|
| v2.0.0-beta.10 | 2026-12-27 | 29,600,456 B | `b125d3ba8349f6db30708db3baf8b1728de6be72a7bbdc14e2c9dda8040f36d3` |
| v2.0.0-beta.9 | 2026-12-27 | 29,614,862 B | `313726a9ab513bf265bd8bcf9d02d6ee4a6793a17fba9b755c5e7a1917d407b4` |
| v2.0.0-beta.8 | 2026-12-26 | 29,599,570 B | `005c4e0beb7810c299c24b1ecc8efb77d9e6a11b86d5bf919872bd444ed9d3d5` |
| v2.0.0-beta.7 | 2026-12-26 | 29,590,968 B | `eea5f4c9fade3c11ccdf97b521bd19d0aaf0392aaf3720eb37b6051b493a23c8` |
| v2.0.0-beta.6 | 2026-12-26 | 29,591,405 B | `f75fdc1c64e0a06a746634dc6dc99a2b5546c7a74f0ac6df10900077dc218d34` |
| v2.0.0-beta.4 | 2026-12-11 | 29,501,098 B | `3f81c6f873f468e9f28aa69971453483a96e550c09a138cff698e17b94a49875` |
| v2.0.0-beta.3 | 2026-12-09 | 29,523,148 B | `33dbe7a18ad9f52a8771e999049c16be1afe89ff27591e1aa09270ac561f43d4` |
| v2.0.0-beta.2 | 2026-12-02 | 28,888,684 B | `786d8618a448cb5f222b71a6ea76b9c8707816807f69ec988338d1f1dc4157d4` |
| v1.0.0 (GA) | 2026-11-22 | 28,132,159 B | `5fdd9a824bcc3aadbc4d423edc8604aa88bef7db6ee924b17b7466a206d94962` |

- v1.0.0 (GA) 另有内核包 `mclash-core-1.0.0-win64.zip`（6,306,651 B，`070fc688814f01622b8bf0fec88cef80475ee806f8445db8f4d7996ca2ce6d84`）。
- v2.0.0-beta.5 仅本地构建，未作为 Release 发布（29,495,719 B，`e8bea65d6956d6e156cf28eff9f69fb915993bfb1c9d55f9c209750ec212d6e6`）。
- 每个 Release 的 `SHA256SUMS` 与 `latest.json` 见对应 Release 页面；Gitee 与 GitHub 资产同名同字节（Gitee beta.6 及以前资产名为 `Mclash-`，beta.7 起统一大写 `MClash-`）。

## 仓库分工

| 仓库 | 可见性 | 用途 |
|---|---|---|
| `Mcloud136/MClash-source` | 私有 | 完整源码、构建脚本与文档 |
| `Mcloud136/MClash` | 公开 | 发布产物、更新清单（本仓库） |
| `Mcloud136/v2node-rust` | 公开 | 服务端 / 协议依赖（当前 tag `v0.2.9`，客户端 proto 依赖 `v0.2.6`） |

## 更新链

- 应用内更新读取固定 `updater` 清单：Gitee `releases/download/updater/latest.json` → 本仓库 `master/updater/latest.json` → GitHub `updater` release 资产 → GitHub API `/releases/latest`（仅版本形态 tag）。
- `updater` 为**固定 tag / prerelease**，始终只有一份 `latest.json`（`tag_name` 指向最新发布版本，`browser_download_url` 指向 Gitee 下载地址）；`/releases/latest` 只返回 `v1.0.0`（GA），不被 beta 覆盖。
- 自更新以 NSIS `/S /updatefrom=<pid>` 静默覆盖安装并自动拉起新版本（beta.4 起）。

## 构建流程

产物由源码仓库的 `scripts/build-all.ps1` 生成，四阶段：

1. Rust 内核（`crates/client-core` → `client-core.exe`）
2. 组装载荷目录（内核 + wintun + Flutter 资产）
3. Flutter GUI（`gui/` → `MClash.exe` + `data/`）
4. NSIS 打包（`packaging/flclash.nsi` → 安装包）

- 工具链（beta.10 起）：rustc/cargo stable（1.100.0）、Flutter 3.50.4（Dart 3.14.4）、NSIS 3.12。
- GitHub Actions `CI`（fmt / clippy `-D warnings` / test，Windows + Linux）与 `Release`（tag `v*` 触发，构建并发布 GitHub/Gitee Release 与 updater 清单）。
- **CI 铁律**：工作流中所有 action、依赖、插件、工具必须使用 GitHub 支持的最新稳定版本的最新写法（`actions/checkout@v7`、`actions/cache@v6`（node24）、`Swatinem/rust-cache@v2`、`subosito/flutter-action@v2.24`、`dtolnay/rust-toolchain@stable`），禁止旧版本；CI 日志中不得出现 `Node.js 20 is deprecated`。

## 版本说明

详细变更见 [CHANGELOG.md](CHANGELOG.md)。摘要：

### v2.0.0-beta.10 — 2026-12-27
CI/发布工程与工具链更新（功能同 beta.9）：修复 Windows runner OOM（dev/test 关 DWARF、`CARGO_BUILD_JOBS=2`、测试只跑 `--lib --bins --tests`）；Flutter 3.50.4；action 全部升到最新版本。因 GitHub Actions 账单拦截，由本机按工作流等价步骤构建发布；覆盖升级与全新安装均验证通过。

### v2.0.0-beta.9 — 2026-12-27
多路径第二步：短连接错峰建连竞速（300 ms 间隔、最多 3 路、不同 server、独立 conn_id、先 ACCEPT 者赢）+ 质量门控扩容（重传/Hedge/乱序 gap/竞速触发后阈值降为 32 KiB/256 KiB/1 MiB，竞速时立即 2 lane）。

### v2.0.0-beta.8 — 2026-12-26
多路径可见性（core.log info 级 `session started / lane joined / session ended`；请求页与首页最近请求显示 `HK-x ×N`）+ 上传方向头部阻塞段自适应 Hedge（配套服务端 v2node-rust v0.2.9）。

### v2.0.0-beta.7 — 2026-12-26
多路径 lane 上限 4 → 8（128 KiB → 2、1 MiB → 4、4 MiB → 8 分阶段扩容）；附加 lane 只用 Conservative 账本档（L=8 可容纳 11 条会话）；空闲会话 5 s 回收（配套服务端 v2node-rust v0.2.8）。

### v2.0.0-beta.6 — 2026-12-26
隧道层多路径（VLESS command 3，默认开启）落地：多入口 lane、懒扩容、首字节前静默回退与负缓存、xhttp_memory 账本、断 lane/GOAWAY 恢复；stage1 优化（tcp-concurrent、ECH 预算切片、服务韧性、安装清理、品牌统一等）（配套服务端 v2node-rust v0.2.7）。

### v1.0.0 (GA) — 2026-11-22
首个 1.0 GA 版本。

- 版本号由 `b0.0.1` 升至 `1.0.0`（Cargo / Flutter / NSIS 全链路统一）
- 恢复应用内自动更新检查（读取本仓库 Releases；API 配额耗尽时用网页 302 兜底）
- 移除右上角 PRE 标记（`appEnv` 默认 `stable`）
- 架构：Windows x64，服务化内核（`MclashCore` 服务 + 命名管道）
- 安装包内置 TUN 驱动（wintun 0.14.1）与 sqlite3 原生库
- 测试：**254 passed / 0 failed / 2 ignored**（real-machine 用例需凭据）
- 构建可复现：纯 clone 零叠加、清空 sqlite3 缓存、不设 `PUB_HOSTED_URL` 时 `BUILD_EXIT=0`

## 内核包说明

`mclash-core-*-win64.zip` 含 `MclashCore.exe`、`wintun.dll` 与 `SHA256SUMS.txt`，供已安装用户单独替换内核排查问题；完整安装请使用 setup 包。

## 许可

第三方组件许可见各组件说明（wintun、sqlite3）。
