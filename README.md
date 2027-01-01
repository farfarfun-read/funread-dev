# funread-dev

funread 联合开发仓库，通过 Git 子模块固定各子项目的版本。

Flutter 独立版现位于 [funread-reader](https://github.com/farfarfun-read/funread-reader)。v.0.0.5 用户请在下一版发布后从[发布页](https://github.com/farfarfun-read/funread-reader/releases/latest)手动覆盖安装。原版 [funread-android](https://github.com/farfarfun-read/funread-android) 继续使用原版更新通道。书源分发仍使用 [funread-cache](https://github.com/farfarfun-read/funread-cache)。

## 项目

| 目录 | 别名 | 类别 | 项目 | 说明 |
| --- | --- | --- | --- | --- |
| `apps/funread-core` | `core` | package | [funread-core](https://github.com/farfarfun-read/funread-core) | 核心领域库：规则引擎、阅读服务层、采集源数据模型与采集管线 |
| `apps/funread-server` | `api` | service | [funread-server](https://github.com/farfarfun-read/funread-server) | 后端服务，依赖 `funread` 并对外暴露采集源管理与阅读 HTTP API |
| `apps/funread-admin` | `web` | service | [funread-admin](https://github.com/farfarfun-read/funread-admin) | B 端采集与管理台（Vue 3，`/admin`：采集源、候选源池、人员管理），运行时反代 `/api` 到 `funread-server` |
| `apps/funread-pipeline` | `dat` | package（退化） | [funread-pipeline](https://github.com/farfarfun-read/funread-pipeline) | 数据仓库：初始化、登记采集源、备份与上传脚本 + 数据快照 |
| `apps/funread-android` | `app` | client（独立维护） | [funread-android](https://github.com/farfarfun-read/funread-android) | 单机离线 Android 原生阅读器（Kotlin / `com.farfarfun.funread`，兼容 Legado 书源与 WebDAV，无需后端），走独立 Gradle 与 GitHub Actions 构建发布，不进入 `scripts/setup.sh` 与 `funbuild` |
| `apps/funread-reader` | — | client（独立维护） | [funread-reader](https://github.com/farfarfun-read/funread-reader) | 离线阅读器的 Flutter 界面、系统适配与 Android 打包 |
| `apps/funread-app-engine` | — | Rust 库（独立维护） | [funread-app-engine](https://github.com/farfarfun-read/funread-app-engine) | 嵌入式业务 API，负责书架、书源、事务、授权和 FFI |
| `apps/funread-app-core` | — | Rust 库（独立维护） | [funread-app-core](https://github.com/farfarfun-read/funread-app-core) | 电子书解析、编码、文字处理、排版和图像算法 |
| `apps/funread-client` | `client` | client（独立维护） | [funread-client](https://github.com/farfarfun-read/funread-client) | C 端统一全平台阅读客户端（Flutter：Web 浏览器阅读端 + Android / iOS / Windows / macOS / Linux），对接 `funread-server`，支持跨端同步与单本离线缓存，走独立 Flutter GitHub Actions 构建 |

标为独立维护的项目通过各自的 GitHub Actions 构建，不参与 `scripts/setup.sh` 和 `funbuild`。其余项目的「类别」决定哪些 action 对它有效，见下文「服务生命周期」与「安装 / 升级」。这一列必须与
`scripts/setup.sh` 里的 `resolve_service_app()` / `resolve_package_app()` 一致 ——
两处不一致是缺陷。分类依据与 `funread-pipeline` 为什么是「退化」见
[发布与进程入口约定](docs/project/project-governance/003-release-and-entrypoint.md)。

具体的安装、配置和开发方式见各子项目 README；跨仓库的开发流程见
[本地开发](docs/project/project-governance/002-local-development.md)。

## 快速开始：获取代码

首次克隆时同时拉取子模块：

```bash
git clone --recurse-submodules -b migration/book-cover https://github.com/farfarfun-read/funread-dev.git
cd funread-dev
```

已有仓库（或未使用 `--recurse-submodules` 克隆）可执行：

```bash
bash scripts/init.sh
```

## 离线阅读器

只获取阅读器时，在当前分支的仓库根目录运行

```bash
git submodule update --init -- apps/funread-app-core apps/funread-app-engine apps/funread-reader
```

三个子模块位于同一级。Flutter 的 `api.rev` 固定 API，API 的 `core.rev` 固定 Core。更新时按照 Core、API、Flutter 的顺序先推送发生变更的仓库，并在上层更新对应的完整提交号。等各仓检查和 Flutter 集成验证通过后，在这里一并提交三条子模块指针。阅读器的离线功能无需启动 `funread-server`。

### v1.3.1 迁移进度（2027-01-01）

开发分支支持[原生视频详情和缓存](docs/testing/funread-flutter/zh-CN/README.md#订阅详情视频)。在「订阅 → 更多选项」选择「新建视频源」，或通过「网络导入」添加[公开短片示例](https://raw.githubusercontent.com/farfarfun-read/funread-reader/migration/book-cover/docs/video-source.json)。正文和 RSS、Atom 附件中的视频可点「播放视频」，嵌入网页仍可单独打开。v.0.0.5 尚未包含这些改动。

### v.0.0.5 验证记录

[FunRead Flutter v.0.0.5](https://github.com/farfarfun-read/funread-reader/releases/tag/v.0.0.5) 已发布。[多数 Android 手机下载 ARM64](https://github.com/farfarfun-read/funread-reader/releases/download/v.0.0.5/funread-arm64-v8a.apk)。建议先备份书库。可直接覆盖安装 Flutter v.0.0.4，与原版趣读共存，书库各自独立。

本版调整了书架、底部导航和设置列表的大字号显示，见[原版与 Flutter 对照](docs/testing/funread-flutter/zh-CN/README.md#v005-大字号回放)。在书内打开「朗读设置 → 朗读引擎」，若设备提供音色，可长按「系统默认」选择本次阅读使用的音色。[朗读引擎回放](docs/testing/funread-flutter/zh-CN/reading/README.md#v005-朗读引擎)与组件测试覆盖表单取消和临时音色选择。

[发布提交 `2766008f`](https://github.com/farfarfun-read/funread-reader/actions/runs/52862340872) 通过静态分析、920 项 Flutter 测试、浏览器和 Android 15 中文设备检查。[显示回放](https://github.com/farfarfun-read/funread-reader/actions/runs/52862413049)另对照夜间、1.3 倍字号和宽屏。三份 APK 的签名与 v.0.0.4 相同，版本号均已递增，下载后的 SHA-256 与发布页一致。

### v.0.0.4 验证记录

[v.0.0.4](https://github.com/farfarfun-read/funread-reader/releases/tag/v.0.0.4) 修复了在线正文和旧缓存中连续显示 `&nbsp;` 的问题。退出阅读页再打开即可，无需清空缓存。[在线正文回放](docs/testing/funread-flutter/zh-CN/books/README.md#在线正文和旧缓存中的空格)覆盖多层转义、夜间第 2 页及 Android 7.0 离线重开。另修复接受时间稍快的 WebDAV 云端进度后继续翻页的保存问题，见[进度回放](docs/testing/funread-flutter/zh-CN/reading/README.md#webdav-进度与重开)。部分界面和书源行为与原版仍有差异。

[发布提交 `beab920d`](https://github.com/farfarfun-read/funread-reader/actions/runs/52856727310) 通过静态分析、920 项 Flutter 测试、浏览器对照和 Android 15 中文设备回放。另有 [Android 7.0 x86_64 复验](https://github.com/farfarfun-read/funread-reader/actions/runs/52856731512)和 [Rust API `453c1d8` 验证](https://github.com/farfarfun-read/funread-app-engine/actions/runs/52776912886)。三份 APK 均使用原 Flutter 生产签名，已下载核对 SHA-256 和对应架构的版本号。

### v.0.0.3 与后续开发记录（2026-12-29）

[Flutter v.0.0.3 源码](https://github.com/farfarfun-read/funread-reader/tree/v.0.0.3) 对应提交 `ea566251`，通过 [303 项测试和发布验证](https://github.com/farfarfun-read/funread-reader/actions/runs/52285189713)。该版修复「订阅 → FunRead 源中心 → 精选书源 → 汇总导入页 → FunRead 导入」，确认预览后可选「仅新增」。[中文回放](https://github.com/farfarfun-read/funread-reader/actions/runs/52275760303) 验证 265 条书源入库和重启后筛选。主题设置、其它设置、TXT 目录规则、替换净化和字典规则已有独立入口。[Rust API `242e2af`](https://github.com/farfarfun-read/funread-app-engine/actions/runs/52271901325) 通过 291 项测试，首次初始化规则空表时写入原版 26 条 TXT 目录规则，默认启用 12 条。

**开发版新增，未包含在 v.0.0.3 中**

开发版按旧版 XML、Kotlin 和资源调整了书架布局、搜索、书源管理、主题、备份与恢复、关于和阅读器。文件管理调用 Android 系统查看器。规则管理提供帮助、批量导出和替换规则置顶置底。长按「恢复」可选择本地 ZIP，点击「备份路径」可恢复应用内副本。「本地另存 ZIP」使用系统保存窗口。选择同时备份时，WebDAV 上传失败仍保留本地副本。ZIP 未加密，应用专属目录会随卸载删除。开发版保留用户已有的纸张和字号，未配置时加载「温润米纸」。

书架搜索会请求已启用的书源。未启用书源时显示提示，点搜索按钮和键盘提交都有中文回归用例。[搜索回放](docs/testing/funread-flutter/zh-CN/search/README.md)包含真实书源「青春」的结果、详情和单独的按钮点击路径。开发版的订阅源和书源允许 HTTP、HTTPS、本机和局域网地址，使用系统路由，未在真实 VPN 上验证。HTTP 内容可被网络中间人读取或修改，导入的规则也可能访问内网，请只添加可信来源。应用保存的登录会话和登录表单仍限同源 HTTPS。

[简体中文截图](docs/testing/funread-flutter/zh-CN/README.md) 使用 Flutter `e8c57d5e` 与原版 v1.3.1，包含 55 组历史对照，另有[导入与分组弹窗](docs/testing/funread-flutter/zh-CN/import/README.md)两组新对照。图册涵盖首次启动、日夜首页、系统大字体、宽屏、书架和搜索、书源管理、主题与个人设置。[源中心设备回放](https://github.com/farfarfun-read/funread-reader/actions/runs/52437944682) 验证 265 条书源持久化、重启、筛选、反选和批量增删分组。书源与订阅源支持按显示顺序选中区间和分享 JSON。手动排序下可长按拖动，名称按简体中文排序，域名分组采用公共后缀表。尚未逐站验证解析。

[常规回放](https://github.com/farfarfun-read/funread-reader/actions/runs/52437339657)和[含反向恢复的回放](https://github.com/farfarfun-read/funread-reader/actions/runs/52437951671)分别通过 54 和 55 项检查，涵盖开发版读取原版数据和原版恢复开发版备份。回放还逐条核对了导出的 26 条 TXT 目录规则。

[Flutter 验证](https://github.com/farfarfun-read/funread-reader/actions/runs/52437339657)通过静态分析、337 项测试和[三种显示配置回放](https://github.com/farfarfun-read/funread-reader/actions/runs/52437338291)。[阅读回放](https://github.com/farfarfun-read/funread-reader/actions/runs/52437948231) 核对了同一本中文 TXT 的阅读引导、正文、菜单、编码窗口、目录规则及目录，并验证了手动重分章。按原版调整了章标题、段距、点击区域遮罩和帮助页的滚动边距。移动菜单到其他格子时可暂时取消原菜单，退出时若没有菜单则恢复中心格。详见[逐页差异表](docs/testing/funread-flutter/zh-CN/differences.md)。

[API `38ae62c`](https://github.com/farfarfun-read/funread-app-engine/actions/runs/52427236573) 通过 296 项测试。书源搜索按请求选项指定的字符集编码查询词，覆盖 GBK、GB2312、GB18030 和默认 UTF-8。新导入 TXT 时按 UTF-16 计算章节间距和字数，优先采用间隔超过 1000 个 UTF-16 单元的匹配次数最多的目录规则。同分时按原版顺序选择。旧书不会自动重新分章。有标题的超长章节默认按 100 KiB 阈值拆分，依据解码后 UTF-8 副本计算。可在目录中按书切换，尚未选择规则时需先指定 TXT 目录规则。可在阅读菜单中选用其它 TXT 目录规则，按 UTF-16 位置迁移书签和进度。切换编码按章序和章内位置定位。新导入的 TXT 保留原始字节，非 UTF-8 编码会额外保存解码副本。早期开发版已转成 UTF-8 的文件无法还原原始字节。

### v.0.0.2 历史验证

[FunRead Flutter v.0.0.2](https://github.com/farfarfun-read/funread-reader/releases/tag/v.0.0.2) 对应 Flutter `1d7f97da`、API `b89b8b0`、Core `d823fe39`，原版基线为 `2c7cffd`。趣读 Flutter 使用独立包名 `com.farfarfun.funread.flutter`，可以与原版共存。原版书架可用本地 ZIP 备份恢复，本地书籍文件需另行导入。[v.0.0.1](https://github.com/farfarfun-read/funread-reader/releases/tag/v.0.0.1) 与原版包名相同、签名不同，不能与原版共存。

| 检查 | 结果 |
| --- | --- |
| [入口对照](https://github.com/farfarfun-read/funread-reader/blob/1d7f97da920a9f73fd7dc9f75519fd7d0f7831bd/docs/pages.md) | 45/45 个原版 Activity 和启动别名有对应代码路径。此项不计入页面视觉和交互验收。 |
| [API 验证](https://github.com/farfarfun-read/funread-app-engine/actions/runs/52233844986) | 290 项测试通过，包括严格 GB2312 编码和 EPUB 分卷范围解析。 |
| [生产发布](https://github.com/farfarfun-read/funread-reader/actions/runs/52242540079) | 静态分析、300 项测试、浏览器对照和 48 项 ARM64 模拟器检查通过。ARMv7、ARM64、x86_64 验包、签名并发布。 |
| [两版共存](https://github.com/farfarfun-read/funread-reader/actions/runs/52242540079/job/161558270296) | 在原版 v1.3.1 保持原签名的情况下安装 Flutter 测试签名副本。两个应用分别启动，Android UID 不同，重启原版后原有分组仍在。 |
| [反向恢复](https://github.com/farfarfun-read/funread-reader/actions/runs/52242543595) | 49 项调试设备检查通过，原版恢复 Flutter v.0.0.2 导出的 ZIP 并在重启后保留分组。 |

入口覆盖和自动化验收各有统计范围。新版最低 Android 7.0，原版最低 Android 5.0。TXT 导出附带缓存插图、逐页视觉对照、复杂书源登录与不同厂商真机的后台行为仍未全部对齐或验收。

## 更新子模块

```bash
git submodule update --remote -- apps/funread-core apps/funread-pipeline apps/funread-server apps/funread-admin apps/funread-android apps/funread-client
git add apps/funread-core apps/funread-pipeline apps/funread-server apps/funread-admin apps/funread-android apps/funread-client
```

更新后的子模块提交由当前仓库记录，需要随父仓库一起提交。

## 跨仓库入口

统一入口是 `scripts/setup.sh <action> <target>`，它只做分发 —— 转发给
`apps/<name>/scripts/setup.sh <action>`，不在本仓库重新实现进程或安装逻辑。

action 分两组，**两组的 `all` 含义不同**：

```bash
# 服务生命周期：只对 service 类有效，all = api web
bash scripts/setup.sh start all
bash scripts/setup.sh status api
bash scripts/setup.sh stop web
bash scripts/setup.sh run api                 # 前台运行，Ctrl-C 结束

# 安装 / 升级：对 service + package 都有效，all = api web core dat
bash scripts/setup.sh install-dev all         # 从工作树构建并本地安装
bash scripts/setup.sh install-prod api 1.2.3  # 从索引装指定版本，省略版本=最新
bash scripts/setup.sh upgrade all
bash scripts/setup.sh rollback api 1.2.2      # 版本号必填

bash scripts/setup.sh                         # 不带参数：gum 交互选 action/target
```

对分组外的目标执行 action（例如 `start core` —— `funread` 是 package 类，没有进程）
会直接报错退出，不静默跳过。

不带参数、或漏传 `target` 时，脚本会用 [`gum`](https://github.com/charmbracelet/gum)
弹交互菜单补全缺的部分；没装 `gum` 就必须把参数写全，脚本本身不负责装这个交互依赖。
`rollback` 漏版本号时直接报错而不是进菜单 —— 回滚没有可交互的默认值。

## 构建 / 发布

**`build` / `publish` 不是 `scripts/setup.sh` 的 action。** 构建发布由本仓库根的
`funbuild build` 自己 fan out（它认 `apps/` + `scripts/funbuild.toml` 这个布局）：

```bash
bash scripts/build.sh      # 等价于 funbuild build
```

它递增 `scripts/funbuild.toml` 的共享版本号，用这个版本构建并发布 `apps/` 下每个可发布
应用（跳过 `funread-pipeline`，它标了 `package = false`），最后统一执行一次 `funbuild push`，
把更新后的子模块指针作为一次提交推送。

两个 service 应用各暴露一个命名 CLI（`funread-server` / `funread-admin`），形状为
`<cli> server start|run|stop|status` 加顶级 `upgrade` / `rollback` / `uninstall`；
`scripts/setup.sh` 的 service action 就是转发到这里。契约细节（config 解析顺序、PID
文件位置、`funread-admin` 的反代要求）见
[发布与进程入口约定](docs/project/project-governance/003-release-and-entrypoint.md)。

## 文档

从 [项目总览](docs/project/project-overview.md) 开始 —— 它是文档入口，含完整索引。

---

## 关于 farfarfun

[farfarfun](https://github.com/farfarfun) 是一个专注于实用工具库的开源组织，
涵盖云存储、数据处理、AI、多媒体与开发工具链等方向。

- 🏠 组织主页：<https://github.com/farfarfun>
- 📦 PyPI：<https://pypi.org/user/niuliangtao/>
- 📧 联系：farfarfun@qq.com

本项目基于 [MIT](LICENSE) 协议开源。
