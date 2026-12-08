# FilmCraft for HarmonyOS

把 [FilmCraft](https://github.com/storytold/filmcraft)（纯 Rust + egui 的视频剪辑器）移植到 **HarmonyOS**，产出可在真机安装运行的 DevEco Studio 工程与签名 `.hap`。

- **移植对象**：`storytold/filmcraft` workspace `0.21.1`（tag `v0.21.1`），上游源码以 path 依赖方式引入，**不 patch 上游**
- **应用标识**：显示名 `FilmCraft`；`versionName` `0.21.1`、`versionCode` `2101`；`bundleName` `io.github.shaliuxin.filmcraft.hmos`
- **目标平台**：HarmonyOS 6 / API 26 / aarch64（真机 HPR-W72，2in1 PC，设备 `46G0225429001073`）
- **交付包**：`entry/build/default/outputs/default/entry-default-signed.hap`（v0.20.1：117,024,892 字节，签名 HAP；交付副本 `OneDrive\HAP\FilmCraft-0.20.1.hap`）

![FilmCraft 0.20.1 编辑器真机截图](./docs/filmcraft-0.20.1.jpeg)

---

## 架构（三层）

```
ArkTS (UIAbility + XComponent, libraryname:'filmcraft')
   │  N-API (libfilmcraft.so: init/input/reply/open/drop/attach/resize/detach/frame/active/close/command)
   ▼
C++ N-API 桥 (entry/src/main/cpp/bridge.cpp, napi module "filmcraft")
   │  链接 libfilmcraft_hmos.a
   ▼
Rust 适配层 (native/rust, staticlib "filmcraft_hmos")
   │  path 依赖上游 crates
   ▼
FilmcraftApp (crates/ui-egui) + filmcraft_engine::Session
```

渲染走 **wgpu GLES 后端直绘鸿蒙 `NativeWindow`**，不经 eframe / winit 事件循环。宿主每帧构造 `egui::RawInput`、驱动 `app.logic()` + `app.ui()`，并把 `platform_output` 里的 IME、URL、Viewport 命令翻译成 ArkTS 能力。

界面中文来自上游源码树内嵌的 `crates/ui-egui/src/i18n/zh-cn.tsv`（v0.20.1 仍在，且新增了 22 行翻译），不依赖 `CRAFT_I18N_DIR`；具体加载入口本轮未逐行核实。

---

## 功能与状态

如实区分「真机已验证」与「本轮未覆盖」。

| 能力 | 状态 | 说明 |
| --- | --- | --- |
| aarch64 Rust 静态库 → CMake 链接 → HAP 打包签名 | ✅ 已验证 | `build_native.sh` + `hvigor assembleHap` BUILD SUCCESSFUL，`SignHap` 通过 |
| 真机安装 / 启动 / 持续渲染 | ✅ 已验证 | `hdc install -r` → `aa start`；GPU 合成器持续出帧，进程稳定无 crash |
| 界面中文 | ✅ 已验证 | 菜单（导入/编辑/导出/文件/序列/标记/图形与字幕/视图/窗口/帮助）、监视器、面板、时间轴、状态栏，无方块乱码；0.20.1 顶栏新增的英文 `Discord` 按钮属上游原版文案 |
| 中文输入法（IME） | ✅ 已验证 | 透明锚点 `requestFocus` → `attach(true, textConfig)` → attach 成功后绑定 `insertText` 等回调 → `showTextInput`；宿主按 `platform_output.ime` 显隐键盘；无 12800003 / 12800009 / 201 |
| **关闭窗口保存确认** | ✅ 已验证 | 点标题栏 X 弹出「保存项目／关闭前是否保存对"Untitled"的更改？」三按钮（取消／不保存／保存）；「取消」保留窗口与工程；「不保存」正常 `app exit` 退出，无崩溃 |
| 引擎命令通道 | ✅ 已验证 | 22 条命令覆盖项目／选择／剪贴板／标记／播放头／序列／历史／偏好等子系统，17 条成功、5 条返回预期内的参数校验错误，零崩溃 |
| 菜单下拉 / 面板标签交互 | ✅ 已验证 | 9 个顶部菜单全部展开（中文、禁用置灰、快捷键、子菜单箭头正常），9 个面板标签切换生效，全程零崩溃 |
| 保存按钮 → picker → 写盘 | ✅ 已验证 | 脏工程点 X →「保存」→ 系统「选择路径」对话框（文件名自动填 `Untitled.fcproj`）→ 确认后写入 3402 字节工程文件 → 对话框消失 → 正常 `app exit`。日志链路 `saveproject → savebytes → wrote 3402 bytes` |
| 打开项目 / 导入媒体 | ✅ 已验证 | `openproject`、`openmedia` 均正确唤起系统选择器；点「取消」后 `native.reply` 正常回包，worker 不阻塞，UI 继续响应（菜单可再次展开） |
| 其它文件类请求 | ✅ 已验证 | `Index.ets` 补齐 `openfile`／`relink`／`saveas`／`pickfolder`／`pickfolderat`／`openurl`／`openpath` 分支，并为未知 kind 加兜底回包；全程日志无 `unsupported` |
| 导出大视频 | ⚠️ 部分 | 通过 `Services::export_in_memory` 让导出字节走同一 `savebytes` 通道，但大文件（内存编码 + NAPI 字节传输）尚未真机验证 |
| x86_64 产物 | ⚠️ 编译通过，真机未验证 | 双 ABI（aarch64 + x86_64）release 静态库均已编译；真机设备为 aarch64，x86_64 运行未验证 |

![关闭窗口时的保存确认对话框](./docs/close-confirm.jpeg)

![保存时弹出的系统文件选择器](./docs/save-picker.jpeg)

---

## 上游升级记录（0.17.0 → 0.20.1）

2026-11-15 拉取 `storytold/filmcraft` 上游并升级。正式 tag `v0.20.1`（`cedf0c9b`，2026-11-11）与
`origin/main`（`e4ab3c6a`，2026-11-14）的 workspace version **同为 0.20.1 但已分叉**（tag 独有 3 提交、
main 独有 70 提交）；按用户裁定取**正式 tag**，未采用未发布主线。本地 0.17.0（`8db5334c`）到该 tag
跨度 3666 提交。

- **依赖**：`craft-libs` rev `c5a1cbfb…` → `b72cb4d6…`（1 个新 rev，需联网拉取）；egui `6d518fc…`、
  winit `a517b384…` 未变。适配层属「直接 git 依赖派」，`native/rust/Cargo.toml` 无需改 rev，
  仅用 `cargo metadata` 刷新 `Cargo.lock`（旧 rev 归零、新 rev 命中 7 处）。
- **版本号**：`versionName` `0.20.1`、`versionCode` `2001`（沿用 `major×10000+minor×100+patch`，
  且大于旧值 1700，避开 `9568263 install version downgrade`）；包内 `module.json` 与设备 `bm dump`
  均已核对。
- **适配层零改动**：升级只切上游工作副本（path 依赖）。升级前对 `Index.ets` / `EntryAbility.ets` /
  `lib.rs` / `input.rs` / `bridge.rs` 打 blob 指纹，与已推送 commit 完全一致。
- **升级后回归（真机 `46G0225429001073`）**：单 ABI `cargo check` 44s 通过 → 双 ABI release 11m28s →
  `SignHap` 通过；设备内 0.20.1/2001；中文界面完整渲染；引擎自测 22 条命令正常；
  关窗保存确认「弹框／取消／不保存」三态正常（`Kill Reason:app exit`）；
  IME 日志三连 `ime: show → IME attached → IME listeners bound`；全程无 panic / SIGSEGV /
  12800003 / 12800009。
- **本轮未复验**：「保存」按钮的系统 picker → 写盘链路、中文拼音上屏、x86_64 真机运行。
  交互类修复按移植总纲 §14 的要求仍需人工真机确认。

> 依据：「§24.1 ⭐ 判定「最新版本」时，tag 与 main 可能同版本号却分叉」,
> *craft-鸿蒙移植通用检查清单.md*, 本地工作区 `C:/Users/mingh/WorkBuddy/2026-11-01-23-18-01/`,
> 15 Nov. 2026.

---

## 上游升级记录（0.20.1 → 0.21.0）

2026-11-29 拉取 `storytold/filmcraft` 上游并升级。正式 tag `v0.21.0`（`1d72183dba1a`，
「Release: FilmCraft v0.21.0」，2026-11-28）；`origin/main` 与之仅 2 ahead / 6 behind，基本同步、
无歧义，取正式 tag。本地 `v0.20.1`（`cedf0c9b`）到该 tag 跨度 580 提交、911 文件。

- **关窗重构（语义保持，宿主零改动）**：上游把旧 `logic_control` 里的
  `close_requested() && intercept_quit → CancelClose` 重构为 `framework::close_path`
  （在 `logic()` 末尾）调 `craft_ui::shell::embed::logic(ctx, || …CloseDecision)`；
  `embed::logic` 在 `windows::root_close_requested(ctx) && Close == Hold` 时调
  `windows::hold_close(ctx)` 发出 `ViewportCommand::CancelClose`。脏工程仍发 `CancelClose`、
  作答后仍发 `Close`，故宿主 `close_action()`（监听 `CancelClose`→Cancel、`Close`→Request）
  无需改动即保持三态。按 §27.4 仍需真机点 X 跑 Save / Don't Save / Cancel 三态回归。
- **依赖**：egui rev `6d518fc…` → `f502528…`（适配层 `native/rust/Cargo.toml` 与 `eframe-ohos`
  shim 两处 git 依赖同步改，后者是旧 rev 残留 16 处的根因）；`craft-libs` rev `a4db799…`
  （锁中 52 处）；winit `a517b384…` 保留、`wgpu-hal` vendored `30.0.1` 保留。
  B 派刷锁：`cargo metadata` 后旧 rev 归零、`f502528`×13、`a4db799`×52、`raw-window-handle` 单一 `0.6.2`。
- **新增 `HasWindowHandle` 要求（唯一编译阻塞）**：v0.21.0 `crates/ui-egui/src/framework.rs:201`
  在 ui 首帧调 `embed::before_ui(ctx, frame)`，签名要求 `frame: &impl raw_window_handle::HasWindowHandle`。
  OHOS 走 `#[cfg(not(windows))]` 分支只 `let _ = window;` 丢弃句柄（窗口由适配层 wgpu GL 后端
  从 XComponent surface 持有，不经此）。修复：`eframe-ohos` shim 新增 `raw-window-handle = "0.6"`
  依赖并让 `Frame` 实现 `HasWindowHandle`（`window_handle` 返回 `Err(HandleError::Unavailable)`，
  诚实且永不被读取）。
- **版本号**：`versionName` `0.21.0`、`versionCode` `2100`（沿用 `major×10000+minor×100+patch`，
  大于旧值 2001，`hdc install -r -d` 可覆盖并保留沙箱数据）。
- **验收（截至本轮）**：单 ABI `aarch64-unknown-linux-ohos` `cargo check` 通过（25s，
  `eframe`/`filmcraft-ui-egui v0.21.0`/`filmcraft-hmos` 三 crate 全绿；残留仅为 §24.3 的
  「patch 未使用」常规提示）。双 ABI release、`SignHap`、真机三态回归待下一节跑完补记。

> 依据：「§24.3 winit/egui patch 未使用是常规提示」与「§27.4 升级后宿主缝签名/行号漂移、
> 关窗三态真机回归」，*craft-鸿蒙移植通用检查清单.md*, 本地工作区
> `C:/Users/mingh/WorkBuddy/2026-11-01-23-18-01/`, 29 Nov. 2026.

---

## 上游升级记录（0.21.0 → 0.21.1）

2026-12-08 拉取 `storytold/filmcraft` 上游并升级。正式 tag `v0.21.1`（`b2853f13`，
「Release: FilmCraft v0.21.1」hotfix，2026-12-06 打 tag、GitHub Releases 2026-12-07 正式发布，
draft=False / prerelease=False）；`origin/main` 领先该 tag 2024 提交（含未发布的
`port/ui-framework` 大迁移 PR #5581），但 main 的 workspace 版本仍为 0.21.1、tag 完全包含于
main，不构成 §24.1 的同号分叉，按清单默认取最新正式版 tag。v0.21.0→v0.21.1 跨度极小：
**11 文件、+344/−65**，为 media 相对路径解析修复（#5568：`doc_path.rs` 为主，工程保存
各相对 media 路径的绝对路径并回退）。

- **依赖 rev 零变化**：上游 workspace `Cargo.toml` 仅 version bump（0.21.0→0.21.1），
  egui 家族 rev 仍 `f502528…`、craft-libs 仍 `a4db799…`/`33fb95c7…`、winit `a517b384…`、
  wgpu-hal vendored `30.0.1` 均保留——§24.2 无需改适配层 patch。
- **宿主缝零改动**：未触及关窗机制（`framework::close_path`/`embed::logic`）、`Services` trait、
  `HostHooks`；单 ABI `cargo check` 通过即证签名兼容（§27.4）。
- **版本号**：`versionName` `0.21.1`、`versionCode` `2101`（`major×10000+minor×100+patch`，
  大于旧值 2100，`hdc install -r -d` 可覆盖并保留沙箱数据）。
- **验收**：锁刷新后旧 egui rev `6d518fc` 归零、`f502528`×13、`a4db799`×52、
  `raw-window-handle` 单一 `0.6.2`；单 ABI check 全绿（`filmcraft-hmos v0.21.1`）。
  双 ABI release 通过：aarch64 `.a` 155,231,176 B（machine 183）、x86_64 163,056,286 B（machine 62）；
  `assembleHap` BUILD SUCCESSFUL（SignHap 执行）：未签名 144,177,863 B、
  已签名 `entry-default-signed.hap` 145,400,921 B（MD5 `ba351cf9d68a93c04a054fb96941f61d`，
  交付副本 `OneDrive\HAP\FilmCraft-0.21.1.hap`）；`verify_native.py` 通过。真机回归待人工验收。

> 依据：「§23.1/§24.1 最新版本判定三查」「§24.2 rev 变→先改适配层再刷锁」，
> *craft-鸿蒙移植通用检查清单.md*, 本地工作区 `C:/Users/mingh/WorkBuddy/2026-11-01-23-18-01/`,
> 8 Dec. 2026.

---

## 关闭确认的实现

系统关窗会直接销毁窗口、绕过宿主，因此三层协作拦截：

1. **ArkTS**：`EntryAbility.onWindowStageCreate` 注册 `mainWindow.on('windowWillClose', async (): Promise<boolean> => …)`，回调返回 `true` 拦截并调用 `native.close()`。SDK 26 要求 `Promise<boolean>`；写成同步 `(): boolean` 会报 `10505001 No overload matches this call`。
2. **C++ / Rust**：`wc_close()` → `Message::Close`；下一帧向 egui 注入 `ViewportEvent::Close`。
3. **上游**：`FilmcraftApp::logic_control` 检测 `viewport().close_requested()`，脏工程时 `panels::clip_dialogs::intercept_quit` 弹出保存确认并发出 `ViewportCommand::CancelClose`；用户选 Save / Don't Save 后 `leave()` 置 `quit_confirmed` 并发出 `ViewportCommand::Close`。
4. **宿主 `close_action()`** 只看这两个命令：`CancelClose` → 暂缓关闭（继续绘制对话框）；`Close` → 下一帧重新注入关闭事件再验；无 `CancelClose` → `notify("close")` 通知 ArkTS `terminateSelf()`。

这套机制与姊妹工程 `deckcraft-hmos` 的关窗守卫一致；它依赖上游的 `ViewportCommand`，而不是 `WordApp` 那种 `app.close_requested()` 私有方法。

---

## 文件 IO 宿主缝

上游 FilmCraft 用的是 `HostHooks`（picker 返回**路径字符串**）+ `filmcraft_engine::Services`（`read_file` / `write_file`），
与 WordCraft / DeckCraft 的 `Services::host_save` 并不是同一套接口，鸿蒙侧这样对接：

- `native/rust/src/lib.rs` 把 `OhosServices` 注入 `Session::new()`：`config.files` 沙箱内的路径（autosave、预设、
  媒体缓存）交给原生 `FsServices` 静默写入；用户文档路径则发 `bridge::request("savebytes", path, bytes)`，
  由 ArkTS 弹 `DocumentViewPicker.save` 取得授权 URI 后写盘。上游 `write_project` 正是走 `services.write_file`，
  所以保存 / 另存 / 导出都自动落到这条通道。
- `Index.ets` 的 `receive()` 逐一接收 `HostHooks` 发出的 10 个 kinds：`openmedia`（多选，回 JSON 数组路径）、
  `openproject` / `openfile` / `relink`（单选，复制进 `.inbox` 回真实路径）、`saveproject` / `saveas`（只回建议名，
  不弹第二次 picker）、`pickfolder` / `pickfolderat`（回沙箱可写目录）、`openurl` / `openpath`。
- `bridge::request` 是**阻塞等 `native.reply`** 的，因此所有分支（含未知 kind 的兜底）都必须回包；
  否则 Rust worker 会永久卡在系统选择器上。这一条是该移植最容易踩的坑。

---

## 构建与安装

需要 DevEco Studio（含 OpenHarmony native SDK）、Rust `aarch64-unknown-linux-ohos` target，以及连接好的真机。

```bash
# 1) 还原本机真实签名配置（公开仓库里的是占位符版）
cp signing/build-profile.local.json5 build-profile.json5

# 2) 编译 Rust 适配层（只编真机所需 ABI）
export FC_NATIVE_SDK="/c/Program Files/Huawei/DevEco Studio/sdk/default/openharmony/native"
export FC_NATIVE_TARGETS="aarch64-unknown-linux-ohos"
bash scripts/build_native.sh

# 3) 打包签名 HAP
node "<DevEco>/tools/hvigor/bin/hvigorw.js" assembleHap --mode module \
  -p product=default -p buildMode=debug --no-daemon

# 4) 安装并启动
hdc install -r entry/build/default/outputs/default/entry-default-signed.hap
hdc shell aa start -a EntryAbility -b io.github.shaliuxin.filmcraft.hmos
```

`build_native.sh` 在 Windows 上会用无空格 junction `C:\ohosnative` 绕开 `C:\Program Files` 的路径空格问题。

---

## 签名说明

本仓库的 `build-profile.json5` 是**占位符版**（`signingConfigs: []`），真实证书路径与口令 hex 不入库。本机真实配置保存在 `signing/build-profile.local.json5`（该目录已被 `.gitignore` 屏蔽）。

首次使用请在 DevEco Studio 里用本项目**专属** `bundleName` 做一次自动签名，生成绑定自己设备 UDID 的调试 Profile。**切勿复用其它 craft 工程的 bundleName 或签名 Profile**：Profile 与 bundleName + 设备 UDID 绑定，复用会与该包名已装的旧 App 撞车（真机报 `9568263 版本降级`），且包名上架后永久不可改。

---

## 许可与上游

移植工程沿用上游的 **Apache-2.0 OR MIT** 双许可，许可证全文见 [`LICENSE-APACHE`](./LICENSE-APACHE) 与 [`LICENSE-MIT`](./LICENSE-MIT)。

上游项目：ArtCraft Team and the FilmCraft contributors, *filmcraft*, GitHub, <https://github.com/storytold/filmcraft>, tag `v0.21.0`, workspace version 0.21.0.

---

## ⭐ OHOS 平台判定与资源探测必查（2026-11-11 全项目强制）

> 本节是**跨项目强制条款**，源自 PhotoCraft v0.22.0 的严重缺陷「打开照片报内存不足，只有很小的图片能打开」。
> 权威版见《craft-鸿蒙移植通用检查清单》文首 ⭐ 铁律与 §18。新项目开工、每次上游升级后必须逐项打勾。

**一眼判据**：编译、链接、启动全绿，只有稍大的数据失败，且报错里出现 `0.0 GB is free`、
`0 bytes available`、`0 cores`、`limit 0` 这类**零值** → 先怀疑「资源探测器读不到 → fail-closed 返回 0」，
不要当成真的资源不足，也不要先猜「文件太大 / ArkTS 缓存 / fd 读取」。

**根因**：OHOS triple（`*-unknown-linux-ohos`）仍报告 `target_os = "linux"`。上游凡靠
`#[cfg(target_os = "linux")]` 分派的 Linux 专属逻辑（cgroup / procfs / 内存探测 / 字体路径 / `dlopen` /
系统目录）在鸿蒙应用沙箱里都会被误用。PhotoCraft 的通用 Linux 探测器要求 cgroup v1 挂载带 `memory`
controller 名，而 OHOS 把 memory 控制器挂在 `/dev/memcg`、`mountinfo` 不含 controller 名，应用进程读
`/dev/memcg` 与 `/proc/<pid>/root/sys/fs/cgroup` 均为 `Permission denied`；探测器因此返回
`available_ram = Some(0)`，图片导入准入 `check_fits()` 把每张稍大的照片判成内存不足，真机报错原文是
`not enough memory to open this 6000 × 4000 px image: it needs about 0.1 GB and 0.0 GB is free`
（该设备 `/proc/meminfo` 实际有约 22.2 GiB 可用）。

**本项目自检清单（开工 / 每次上游升级后）**：
- [ ] `grep -rn 'target_os = "linux"\|cfg(unix)' <上游>/crates`，逐个判断平台假设在 OHOS 沙箱里是否成立；重点查「读取系统资源上限」类代码（内存、CPU、磁盘、cgroup、rlimit）。
- [ ] OHOS 专用分支只用 `#[cfg(target_env = "ohos")]`；真正的 Linux 分支写成 `#[cfg(all(target_os = "linux", not(target_env = "ohos")))]`，且 OHOS 交叉编译不得有该模块的 dead_code 警告。
- [ ] 探测器「测不到」必须返回 `UNKNOWN`（让上游走未知资源的保守策略），**绝不返回 `Some(0)`**。
- [ ] 只用沙箱真正可读的数据源（`/proc/meminfo` 的 `MemAvailable`），按单应用口径保守封顶；不要把整机 RAM 原样交给单个任务；由系统管理的 swap/zram 记 0。
- [ ] 平台修复做成独立 numbered patch + `target_env = "ohos"` 分支 + `#[cfg(any(target_env = "ohos", test))]` 的主机可跑纯函数单测，保证上游升级只冲突一个 hunk。
- [ ] 真机前后对照：构造「文件小、解码内存大」的样本，先在旧包复现报错，再 `hdc install -r -d` 覆盖安装验证；不能只跑 `cargo check` / 单测就宣布修好。

> 出处（MLA）：「⭐ OHOS 平台判定与资源探测铁律」与「§18. PhotoCraft 追加经验」，
> *craft-鸿蒙移植通用检查清单.md*, 本地工作区 `C:/Users/mingh/WorkBuddy/2026-11-01-23-18-01/`,
> 11 Nov. 2026. 修复实例见 PhotoCraft `patches/0005-ohos-memory.patch` 与
> `upstream/photocraft/crates/raster/src/memory/system.rs`。

---

## ⭐ 关窗保存确认必查（2026-11-11 全项目强制）

> 本节是**跨项目强制条款**，源自「点系统窗口 X / 返回手势不弹『是否保存』对话框、未保存改动静默丢失」
> 这一**数据丢失级缺陷**。权威版见《craft-鸿蒙移植通用检查清单》文首 ⭐ 关窗保存确认铁律（12 项）、
> §8、§15 / §15.1 / §15.2 与 §19 全项目落地登记。新项目从骨架阶段、每次上游升级后按序打勾。

**为什么最容易漏**：关闭链路跨 ArkTS 拦截层、Rust 逻辑相帧顺序、上游「允许关闭」信号三层，
任一层缺失都能编译通过、正常启动、hilog 甚至全绿，但点 X 就是不弹框。VectorCraft v0.23.0
连续修了两次才闭环——首版只接通道，用户复测仍是「直接关掉、不弹框」。

**现象 → 断点速判**：点 X 直接退出且无日志 → ArkTS 没订阅窗口级关窗事件；
拦到了却静默关窗 → Rust `tick` 在 `run_ui` pass 外 / 「无 CancelClose」被误判成「无未保存」；
弹框但选完保存或丢弃窗口不关 → 没锁存本上游的允许关闭信号；
框根本画不出来 → 关窗时窗口失焦、`active=false` 让 Frame 分支提前返回。

**本项目必查清单（骨架 → 交付，缺一项不算闭环）**：
- [ ] **1. 先查本上游用什么表达「可以关窗」，绝不照抄兄弟工程字段**：
      `grep -rn "close_requested\|allow_close\|quit_requested\|ui.status\|CancelClose\|quit_confirmed" <上游>/apps <上游>/crates`。
      GridCraft 用 `SheetApp::allow_close`；WordCraft 用 `close_requested()` + `quit_requested`；
      VectorCraft 没有 `allow_close`，靠 `unsaved::close_all(app, "quit")` 写 `app.ui.status = "quit"`；
      FilmCraft / DeckCraft 用 `intercept_quit()` 发 `CancelClose`，作答后 `quit_confirmed` + `Close`。
- [ ] **2. ArkTS 只订阅一个窗口级关窗事件**：`EntryAbility.onWindowStageCreate` 里
      `getMainWindowSync().on('windowWillClose', async (): Promise<boolean> => …)`。SDK 26 契约：
      `return true` = 拦截（窗口保留）、`false` / reject = 放行；写成同步 `(): boolean` 会报
      `10505001 No overload matches this call`。别同时注册 `windowStageClose` / `onPrepareToTerminate`
      （优先级冲突，见 §8）；WordCraft 的 `windowStageClose` 是另一套已验证写法，照抄前先核 SDK 声明。
- [ ] **3. 回调内直连、无条件拦截**：`native.close(); return true;`，**不要** `closeGuard.ets` 那种跨模块
      单例回调（多一层「两文件是否共享同一模块实例」的不确定性，见 §15.2）。Rust 确认后由页面
      `receive('close')` → `terminateSelf()`，该路径不会再触发 `windowWillClose`，无需「已确认放行」标志。
- [ ] **4. 返回手势也要消费**：`onBackPress()` 转发 Escape（键码 2070）并 `return true`，
      否则返回手势直接销毁页面，同样绕过未保存确认。
- [ ] **5. 头号根因：Rust `editor_frame` 把 `tick` / `finish_ime_logic` 放进 `ctx.run_ui` 的 pass 内、
      `ui()` 之前**，用 `current_pass_index() == 0` 防多 pass 重复。只要上游 logic 读 `ctx.input()`
      （`close_requested` / `focused` / zoom / viewport）就必须如此：pass 外只能读上一帧 input，
      `ViewportEvent::Close` 当帧不可见 → 上游不发 `CancelClose` → 宿主误判「无未保存」→ 静默关窗（§15.1）。
      对照物：eframe `App::logic`、web shell `logic`、GridCraft `editor_frame` 三者顺序一致。
- [ ] **6. 关窗判定不能反向推断**：`CancelClose` 优先暂缓（等用户作答）；**绝不**把「本帧没有
      `CancelClose`」当成「无未保存」直接 Confirm；锁存第 1 项查到的允许关闭信号后放行一次，
      加 `terminating` 防重复 `notify("close")`。用户点 Cancel 时上游不发信号、窗口自然保留。
- [ ] **7. 关窗期间强制出帧**：`Message::Close` 里 `active = true; bridge::resume()`，
      Frame / vsync 请求 / repaint 排帧的 active 判断在校验期间放行（`active || close`）。
      否则系统 X 先触发 `onBackground → active(false)`，保存框永远画不出来。
- [ ] **8. 三段诊断日志**：`system X forwarded` → `saveChanges pending, window kept` →
      `confirmed, notifying host`（Rust `bridge::notify(0,"diagnostic",…)` + ArkTS `console.info`），
      真机点一次 X 就能从 hilog 读出全链路，无需合成输入。
- [ ] **9. 构建与包内校验**：`cargo check` → 双 ABI release → `assembleHap` → 包内 ArkTS 字节码含
      `windowWillClose`、`.so` 含三段诊断文案 → `hdc install -r -d` 覆盖安装；别只改源码就宣布修好。
- [ ] **10. 真机三态人工验收不可省**：制造未保存改动 → 点 X → **亲眼看到**「是否保存」框；
      分别试 Save / Don't Save / Cancel，前两者应出现 `confirmed, notifying host` 且窗口关闭，Cancel 保留。
- [ ] **11. 验收判据写进移植报告**：`RegisterListener: [windowWillClose, 1]` 只证明**监听器注册**，
      **不等于修好**；必须有用户真机点 X 的实证日志 / 截图才算闭环。VectorCraft 首版正是栽在这里。
- [ ] **12. 多窗口 2-in-1 设备不发合成点击**：合成点击会被误路由并改动邻窗
      （VectorCraft 曾在 GridCraft 单元格误写 `7`），此项一律请用户手点。

> **升级 / 回归**：上游大版本升级可能改宿主帧顺序或允许关闭字段名，按第 1、5、6 项重新 `grep`，
> 再跑一次第 10 项三态验收。
>
> 出处（MLA）：「⭐ 关窗保存确认铁律」与「§15. 关窗保存守卫」，
> *craft-鸿蒙移植通用检查清单.md*, 本地工作区 `C:/Users/mingh/WorkBuddy/2026-11-01-23-18-01/`,
> 10–11 Nov. 2026.
