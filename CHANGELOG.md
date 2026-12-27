# 更新日志 — MClash

本文件按版本倒序记录 MClash Windows 发布版本的变更。完整发布说明见各版本
[GitHub Release](https://github.com/Mcloud136/MClash/releases) / [Gitee Release](https://gitee.com/wxbns/Mclash/releases) 页面与源码仓库 `docs/release-*.md`。

## v2.0.0-beta.10 — 2026-12-27

CI/发布工程与工具链更新版（业务功能与 beta.9 相同，无 Rust 业务代码改动）。

- **修复 Windows GitHub runner OOM 导致的 CI/Release 失败**：`ci.yml` / `release.yml` 增加 `CARGO_PROFILE_DEV_DEBUG=0`、`CARGO_PROFILE_TEST_DEBUG=0`、`CARGO_BUILD_JOBS=2`；测试命令改为 `cargo test --workspace --lib --bins --tests`（examples/benches 不再被测试门禁编译）。
- **CI 铁律**：工作流 action/依赖/工具统一使用 GitHub 支持的最新稳定版本——`actions/checkout@v7`、`actions/cache@v6`（node24，消除 Node.js 20 弃用警告）、`Swatinem/rust-cache@v2`、`subosito/flutter-action@v2.24`、`dtolnay/rust-toolchain@stable`。
- **Flutter 固定版本 3.50.0 → 3.50.4**（当前 stable，Dart 3.14.4）。
- 因 GitHub Actions 账单拦截，本版由本机以 Flutter 3.50.4 / NSIS 3.12 / rustc 1.100.0 按工作流等价步骤构建并发布；本机覆盖升级（beta.9 → beta.10）与卸载后全新安装均通过。

## v2.0.0-beta.9 — 2026-12-27

多路径第二步：短连接错峰建连竞速 + 质量门控扩容（服务端保持 v2node-rust v0.2.9）。

- **短连接错峰建连竞速**：主入口 300 ms 内未获合法 ACCEPT 才追加下一路（必须不同 `server` 域名，最多 3 路，每路独立 `conn_id`）；先 ACCEPT 者赢并成为主 lane；已 ACCEPT 的输家发 `RST code=0` 释放；单节点同 server 不竞速；仅在竞速发生时输出 info 日志。
- **质量门控扩容**：RTO 重传 / 上传 Hedge / 接收乱序 gap / 建连竞速任一发生即单向置 `quality_degraded`，扩容阈值由 128 KiB/1 MiB/4 MiB 降至 32 KiB/256 KiB/1 MiB；竞速发生时立即 JOIN 第二条 lane；`multipath session ended` 行追加 `quality=`、`race=`。
- 门禁：本机 `client-core` lib 480 passed，221 Linux lib 341 passed；CI Release run `51997393924` success。

## v2.0.0-beta.8 — 2026-12-26

多路径可见性 + 头部阻塞段自适应 Hedge（客户端），配套服务端 v2node-rust v0.2.9。

- **可见性**：`core.log` 默认 info 级输出 `multipath session started / lane joined / join failed / lane closed / session ended`；`lanes` 字段经 tracker → `requestTraffic` → GUI，请求页与首页最近请求出口显示 `HK-x ×N`；请求详情代理链追加 `×N`。
- **上传方向头部阻塞段自适应 Hedge**：队头段等待 `H=clamp(1.5×SRTT×factor, 50 ms, 1500 ms)` 后在另一条健康 lane 发同 offset DATA 副本；预算 `min(512 KiB, 64 KiB + acked/10)`；胜率低自动暂停；粘性 `hedged` 保证每段最多一次。
- 门禁：本机 lib 470 passed、221 Linux 341 passed；CI Release run `51970314172` success。

## v2.0.0-beta.7 — 2026-12-26

多路径 lane 上限 4 → 8（配套服务端 v2node-rust v0.2.8）。

- `MAX_LANES=8`；分阶段懒扩容：累计应用字节 128 KiB → 2 lane、1 MiB → 4 lane、4 MiB → 8 lane。
- 附加 lane（JOIN）只用 `xhttp_memory` Conservative 档：L=2 30 条、L=4 19 条、L=8 11 条（512 MiB 账本）。
- 空闲会话最后一条 lane 关闭后 5 s 回收（有在途数据或半关闭仍 45 s）。
- 门禁：本机 lib 455 passed。

## v2.0.0-beta.6 — 2026-12-26

隧道层多路径（VLESS command 3，默认开启、无开关）+ stage1 优化（配套服务端 v2node-rust v0.2.7）。

- 多路径：`load-balance` 组多入口 lane / 单节点重复，最多 4 条 lane；128 KiB 懒扩容；首字节前静默回退 command 1 与节点级负缓存；`xhttp_memory` 账本准入；半关闭、断 lane、h2 GOAWAY 恢复。
- stage1：`tcp-concurrent`、ECH 预算切片、`v2node-proto` v0.2.6 `EncryptedStream`、GUI 服务韧性、安装/卸载清理与 64 位注册表视图、品牌统一 MClash、XHTTP 进程预算 512 MiB。
- 门禁：本机 lib 451 passed。

## v2.0.0-beta.5 — 2026-12-12（未发布）

- 仅本地构建（`dist/MClash-2.0.0-beta.5-windows-amd64-setup.exe`，29,495,719 B，SHA256 `e8bea65d6956d6e156cf28eff9f69fb915993bfb1c9d55f9c209750ec212d6e6`），未作为 Release 发布。
- 内容：unified-delay 探测语义、GUI 默认延迟探测改用 Verge HTTP URL、BoringSSL Linux clang 构建脚本与 CI BoringSSL 缓存步骤。

## v2.0.0-beta.4 — 2026-12-11

- 删除域名嗅探并保留 fake-ip；DoH 测试隔离；清理 GUI sniffer 配置入口。
- XHTTP 进程预算提升三分之一（256 MiB → 341.33 MiB，Full 20 → 27）。
- 自更新链修复：Gitee 固定 `updater` release、清单纯文本 JSON 解析、prerelease 版本比较、NSIS 自更新 `/S /updatefrom=<pid>` 等待退出并重启。
- 资产为同 tag 本地构建（当时 CI Windows BoringSSL 缺口导致 release 工作流失败）。

## v2.0.0-beta.3 — 2026-12-09

- 数据面性能：自适应 XHTTP h2 window、下行解耦、TUN 快队列/背压与中继账本、GUI 轮询优化（dashboard 只取最新连接、节点选择搜索防抖）。
- 安装包版本元数据对齐（NSIS 2.0.0.3）。

## v2.0.0-beta.2 — 2026-12-02

- XHTTP stream-up 生产支持、packet-up over TLS/h2、Gitee-first 更新发现、GitHub/Gitee 双 Release 发布流程。
- 能力令牌与入口治理、ALPN/HTTP 头校验、ECH strict 失败关闭。

## v1.0.0 (GA) — 2026-11-22

首个 1.0 GA 版本：版本号由 `b0.0.1` 升到 `1.0.0`（Cargo / Flutter / NSIS 全链路统一）；恢复应用内自动更新检查；移除 PRE 标记；Windows x64 服务化内核（MclashCore 服务 + 命名管道）；内置 wintun 0.14.1 与 sqlite3 原生库。
