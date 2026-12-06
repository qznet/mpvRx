# mpvRx v3.3.0 · MediaCodec embed TV 定制版

基于上游 **v3.3.0**（2026-12-05 正式版，`a877dd40bd`），面向 Android TV 的定制构建。版本号跟随上游 `3.3.0`。

## 本 fork 的改动

1. **MediaCodec embed 默认开启** — 上游默认 `false`，我们改为 `true`，零拷贝 HW+ 输出开箱即用。设置项本身是上游原生的（设置 → 解码器 → Use MediaCodec embed），可随时手动关闭。
2. **全屏 DPAD 上下键 ±0.1 调速** — 仅在全屏播放、无面板/弹窗、未暂停时生效；每次 ±0.1，范围 0.1–4.0。提示使用系统原生 Toast，避免大白边；暂停或打开面板后上下键恢复正常遥控器导航。
3. **CI 构建** — 平时 dispatch 默认只出 fongmi v7a 薄包；本 Release 为 `v7a + arm64` 全量包。

其余代码**全部跟随上游 v3.3.0**，旧的静态 OSD、View 层 DAR、自建 AAR 等定制已刻意废弃。

## 内核与上游特性

- 内核：官方 `mpvlib-fongmi 1.1.9`（4 ABI，含 FongMi seek fix）
- 动态 OSD（`MpvSurfaceHost`）、`android-video-rect` 画面比例
- TV 解码器选择按钮（PR #975）、Android 9 正则崩溃修复（#976）均已上游
- TV 遥控器快进时长可选、Back 键行为可配置（v3.2.0 新增）
- **MediaCodec embed 下截图/截帧可用**（#1053，v3.3.0 新增）
- **退出 MediaCodec 更快 + D-pad 焦点可到字幕操作项**（#1063，v3.3.0 新增）
- **SMB 三路 512 KiB 并发预读**（#1073）+ SFTP seek 后立即关 channel（#1074，v3.3.0）
- gpu-next 默认关闭（需在设置 → 解码器手动开），Vulkan 仍 opt-in
- HDR 管线重构（Linear Passthrough / renderer 兼容性改进，v3.2.0）
- 网络页 TV 焦点优化：URL 输入框移到已保存连接下方、扫过不弹键盘（我们的 issue #1035，已进 v3.2.0）
- 局域网服务器发现（#1033）、快进 OSD、统计页 Off、浏览器默认值均已上游原生

## 实机验证

已在 TCL / 雷鸟 Android TV（Android 9，Mali-G52）验证：连续快进无卡死、画面比例正确、调速无白边、字幕与单层 Dolby Vision 正常。

## 安装提示

本包使用 CI 临时签名，与旧版签名不同，**请先卸载旧版再安装**。
