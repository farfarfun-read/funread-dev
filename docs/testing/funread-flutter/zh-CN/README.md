# 趣读 Android 简体中文界面对照

[GitHub Actions 设备回放](https://github.com/farfarfun-read/funread-reader/actions/runs/52500128450) 在同一台 Android 15 模拟器上安装原版 v1.3.1 和 Flutter 开发版 [351ad34f](https://github.com/farfarfun-read/funread-reader/commit/351ad34f)。系统语言为简体中文，屏幕为 320 × 640，密度为 mdpi。下图为两版首次安装后的日间界面，保留原始截图，系统时间和网络图标随拍摄时刻变化。

## 订阅详情视频

### Flutter 专用视频源

在「订阅 → 更多选项 → 网络导入」粘贴[公开短片源地址](https://raw.githubusercontent.com/farfarfun-read/funread-reader/migration/book-cover/docs/video-source.json)。选择「视频实测 → 趣读 · 公开短片」，点「花开」或「Sintel 预告片」进入详情。示例使用 MDN 和 W3C 提供的 MP4 链接。

也可从「新建视频源」录入。按[示例列表](https://github.com/farfarfun-read/funread-reader/blob/migration/book-cover/docs/video-catalog.json)填写列表规则 `$.items`、名称 `$.title`、链接 `$.url` 和可选简介 `$.description`。如果链接已经是播放地址，「播放」里的规则留空。如果还需访问详情页，填 `video@src`、`source@src` 或相应 JSON 路径。编辑器保存时会自动加上 `@video:`，普通订阅源无需修改。

详情页提供暂停、拖动、全屏、收藏和分享。允许缓存的公开文件完整接收后显示「已缓存」，点旁边的删除按钮即可清除。缓存最多保留 24 小时，总量限制为 512 MiB。列表和详情页仍可能需要联网，地址变化时会重新请求视频。HLS、DASH 仅在线播放。播放器不携带来源的登录 Cookie 或授权头。

### Android 设备回放

[开发分支 f192013e 的 Android 回放](https://github.com/farfarfun-read/funread-reader/actions/runs/53163844648/job/164631927183)在模拟器上导入本地 HTTP 订阅「短片精选」。列表给出标题、简介和详情页链接，播放规则 `video@src` 从详情提取相对地址。连续打开两次「测试短片」，服务器收到两次详情请求，只有一次视频请求。删除后界面恢复自动缓存提示。

| 首次播放 | 缓存重播 |
| --- | --- |
| ![视频详情与简介](video-detail.png) | ![直接读取缓存](video-replay.png) |

普通订阅「内网书单」从正文点「播放视频」后依次显示红、绿两帧。进入全屏后按一次返回键回到详情，再按一次回到正文。点「打开嵌入页面」，由网页脚本设置标题「脚本播放器就绪」。再次返回后可以收藏文章。

| 起始画面 | 后续画面 | 嵌入页 |
| --- | --- | --- |
| ![红色画面](rss-video-red.png) | ![绿色画面](rss-video-green.png) | ![网页脚本更新标题](rss-script-player.png) |

[静态分析和 935 项 Flutter 测试](https://github.com/farfarfun-read/funread-reader/actions/runs/53163845131/job/164630267561)、[Android 设备回归和浏览器对照](https://github.com/farfarfun-read/funread-reader/actions/runs/53163845131)均通过。[附件解析测试](https://github.com/farfarfun-read/funread-app-engine/actions/runs/53078549338)覆盖 RSS、Media RSS 和 Atom。网页仅在订阅源启用且允许 JavaScript 时运行脚本。正文中的脚本不会执行。设置了资源过滤的源仍限制直连播放。回放使用本地合成 WebM，未覆盖需要登录、DRM 或特定解码器的站点。

### 线上视频源抽测（2027-01-01）

在「订阅 → 更多选项 → 网络导入」粘贴[三条视频订阅的 JSON 地址](https://raw.githubusercontent.com/farfarfun-read/funread-reader/7226274d0a45d788f35deacbdcdaa77e21694b14/docs/rss-video.json)。导入后选择「视频实测」分组。样例来自 [FunRead 公开订阅快照](https://farfarfun-read.github.io/funread-cache/dist/rss/all/index.html)，使用迁移分支的播放器修复。v.0.0.5 仍会关闭网页脚本。

| 来源 | 规则与实测 |
| --- | --- |
| 虎牙直播 | 旧规则读 roomName，10 个分类首页共 589 行中只有 296 行有房间名。改读 introduction 后 589 行均有标题和房间号，抽查英雄联盟第 2 页另有 120 行。点击列表项直接打开 HTTPS 播放器。 |
| 央视网 | 从移动首页进入新闻视频详情，播放器时间正常推进。 |
| 哔哩哔哩 | 排行和最新列表接口返回 HTTP 412。移动首页可进入视频详情并播放，复测时出现验证码，仍受站点限制。 |

[迁移提交 e3678ef2](https://github.com/farfarfun-read/funread-reader/actions/runs/53087037978) 修复了直接指向数组的 JSONPath 列表规则。静态分析、930 项 Flutter 测试、Android 回放和浏览器检查通过。虎牙导入测试使用本地响应，检查空房间名、播放地址和第二页请求。

网页抽测使用 Chromium，分别检查视频元素的就绪状态、画面宽度和播放时间。每站抽查一个可播放的页面，未在 Android 上逐个验证公网直播间。上面的 Android 回放使用本地测试视频。

## v.0.0.5 大字号回放

[Flutter 2766008f 与原版 v1.3.1](https://github.com/farfarfun-read/funread-reader/actions/runs/52862413049/job/163652376553) 对照日间、夜间、1.3 倍字号和 412 × 892 宽屏下的书架、发现、订阅和我的。下图使用 320 × 640 屏幕和 1.3 倍字号。书源管理等设置的标题与说明均完整可见，开关、文字和图标边缘仍有差异。

| 原版 v1.3.1 | Flutter v.0.0.5 |
| --- | --- |
| ![原版大字号我的](original-large-my-005.png) | ![Flutter 大字号我的](flutter-large-my-005.png) |

## 首次启动

| 原版 v1.3.1 | Flutter 开发版 |
| --- | --- |
| ![原版隐私政策](original-privacy.png) | ![开发版隐私政策](flutter-privacy.png) |
| ![原版帮助](original-help.png) | ![开发版帮助](flutter-help.png) |
| ![原版本地密码](original-local-password.png) | ![开发版本地密码](flutter-local-password.png) |

## 四个首页

| 原版 v1.3.1 | Flutter 开发版 |
| --- | --- |
| ![原版书架](original-home.png) | ![开发版书架](flutter-home.png) |
| ![原版发现](original-discovery.png) | ![开发版发现](flutter-discovery.png) |
| ![原版订阅](original-rss.png) | ![开发版订阅](flutter-rss.png) |
| ![原版我的](original-my.png) | ![开发版我的](flutter-my.png) |

设备脚本比较了四个底栏按钮的中文标签、顺序、边界和选中状态。四个按钮均宽 80、高 50，顶部位于 y=566。其余视觉细节由人工对照。订阅名称换行、图标边缘、主题选项、Web 服务开关和设置分隔线仍有差异。下方补充了夜间、大字体和宽屏的四个首页。电子墨水屏和其它组合仍待核查。

## 夜间、系统大字体与宽屏

[简体中文显示回放](https://github.com/farfarfun-read/funread-reader/actions/runs/52500794567) 在同一台模拟器上分别设置系统夜间模式、字体缩放和屏幕宽度，重启两版应用后逐一打开四个首页。各组分别改变一个条件，未组合测试。宽屏下两版都能完整显示「FunRead 源中心」，小屏下截断位置有差异。大字体下「我的」行距仍有偏差，夜间模式的图标和开关也有差异。

### 夜间 · 320 × 640

| 原版 v1.3.1 | Flutter 开发版 |
| --- | --- |
| ![原版书架](original-night-home.png) | ![开发版书架](flutter-night-home.png) |
| ![原版发现](original-night-discovery.png) | ![开发版发现](flutter-night-discovery.png) |
| ![原版订阅](original-night-rss.png) | ![开发版订阅](flutter-night-rss.png) |
| ![原版我的](original-night-my.png) | ![开发版我的](flutter-night-my.png) |

### 系统字体 1.3 倍 · 320 × 640

| 原版 v1.3.1 | Flutter 开发版 |
| --- | --- |
| ![原版书架](original-large-home.png) | ![开发版书架](flutter-large-home.png) |
| ![原版发现](original-large-discovery.png) | ![开发版发现](flutter-large-discovery.png) |
| ![原版订阅](original-large-rss.png) | ![开发版订阅](flutter-large-rss.png) |
| ![原版我的](original-large-my.png) | ![开发版我的](flutter-large-my.png) |

### 宽屏 · 412 × 892

| 原版 v1.3.1 | Flutter 开发版 |
| --- | --- |
| ![原版书架](original-wide-home.png) | ![开发版书架](flutter-wide-home.png) |
| ![原版发现](original-wide-discovery.png) | ![开发版发现](flutter-wide-discovery.png) |
| ![原版订阅](original-wide-rss.png) | ![开发版订阅](flutter-wide-rss.png) |
| ![原版我的](original-wide-my.png) | ![开发版我的](flutter-wide-my.png) |

### 设置项间距复核

参照原版 [view_preference.xml](https://github.com/farfarfun-read/funread-android/blob/2c7cffd/app/src/main/res/layout/view_preference.xml)，设置项上下留白 10 dp，标题与说明间隔 3 dp。下表对照[上一次截图](https://github.com/farfarfun-read/funread-dev/tree/4db5412/docs/testing/funread-flutter/zh-CN)和本次截图。两次均取同一轮中原版与开发版的 PNG，裁掉顶部和底部各 24 像素后，统计 RGB 任一通道相差超过 32 的像素数。该数字只用于查找视觉差异，不能衡量功能完成度。

| 页面 | 调整前 | 调整后 |
| --- | ---: | ---: |
| 我的，日间 | 9,843 | 2,994 |
| 我的，夜间 | 10,864 | 5,979 |
| 我的，系统字体 1.3 倍 | 18,129 | 12,541 |
| 我的，宽屏 | 15,469 | 4,247 |
| 阅读菜单帮助 | 31,306 | 13,692 |
| 设置编码 | 21,638 | 8,069 |
| 备份与恢复 | 12,391 | 11,018 |

按旧版图标尺寸和分组间距排列后，封面设置页的明显差异像素从 13,060 降至 2,336，主题设置页从 17,858 降至 4,567。相较上一轮，大字体下「我的」从 12,477 略增至 12,541。调整英文说明行高后，备份页同步设置的偏移缩小。开关样式和多行说明换行位置仍有差异。

[逐页差异表](differences.md)列出了全部 55 组对照。与 `4db5412` 相比，明显差异减少的有 33 组，持平的有 22 组。书架菜单由 11,511 降至 6,094，搜索菜单由 4,711 降至 3,910。55 组中尚无整幅取样区逐像素相同的页面。

## 书架和搜索

[查看书源搜索回放](search/README.md)，包括中文书名、搜索范围、点击搜索和打开详情。另有[内网书源的界面对照](books/README.md)，覆盖导入、搜索、详情、分组、目录、试读、退出提示和整书换源、长按来源、单章替换和夜间旧缓存缩进。

| 原版 v1.3.1 | Flutter 开发版 |
| --- | --- |
| ![原版书架菜单](original-shelf-menu.png) | ![开发版书架菜单](flutter-shelf-menu.png) |
| ![原版书架布局](original-shelf-layout.png) | ![开发版书架布局](flutter-shelf-layout.png) |
| ![原版搜索](original-search.png) | ![开发版搜索](flutter-search.png) |
| ![原版搜索菜单](original-search-menu.png) | ![开发版搜索菜单](flutter-search-menu.png) |

## 精选书源导入

从「订阅 → FunRead 源中心 → 精选书源 → 汇总导入页」进入第 1 批，点击「FunRead 导入」，确认下载后，预览默认勾选新增项目。核对数量后点「确认」。[同一份书源的导入窗口和自定义分组对照](import/README.md)另外记录七类预览、书源与订阅源菜单、自定义分组和四处网络导入窗口。

| 源中心网页 | 导入预览 | 重启后进入「我的 → 书源管理」 |
| --- | --- | --- |
| ![网页导入按钮](center-batch.png) | ![导入前选中 264 条](center-review.png) | ![重启后有 264 条，当前未勾选任何条目](center-managed.png) |

导入预览会等书源入库成功后才关闭。写入时不能重复提交，失败后可保留编辑和勾选重试。本次预览为 264 条，覆盖 0 条。强制停止应用后，脚本读取 SQLite 及其预写日志，逐文件比对设备端 SHA-256 并运行 SQLite 快速完整性检查，核对书源表中有 264 条。重新启动后，先全选再反选使底栏计数从 0/264 变为 264/264，再回到 0/264。输入不存在的书源名后列表为空，清除筛选恢复 264 条。脚本随后为所有书源[添加临时分组](center-group.png)并移除，再次强制停止应用，按网址逐条核对所有分组与操作前相同。线上清单会更新，回放以当次预览数量为准。此检查未逐一验证各站的搜索、登录、目录和正文解析。

## 「我的」中的 11 个二级页面

这一组截图记录两个客户端首次打开页面后的状态。原版首次出现的帮助弹窗已关闭。书源管理截图在导入前拍摄，导入后的列表见上方。页面截图只反映可见内容。

| 原版 v1.3.1 | Flutter 开发版 |
| --- | --- |
| ![原版书源管理](original-book_source_manage.png) | ![开发版书源管理](flutter-book_source_manage.png) |
| ![原版TXT 目录规则](original-txt_toc_rule.png) | ![开发版TXT 目录规则](flutter-txt_toc_rule.png) |
| ![原版替换净化](original-replace_purify.png) | ![开发版替换净化](flutter-replace_purify.png) |
| ![原版字典规则](original-dict_rule.png) | ![开发版字典规则](flutter-dict_rule.png) |
| ![原版备份与恢复](original-backup_restore.png) | ![开发版备份与恢复](flutter-backup_restore.png) |
| ![原版主题设置](original-theme_setting.png) | ![开发版主题设置](flutter-theme_setting.png) |
| ![原版其它设置](original-other_setting.png) | ![开发版其它设置](flutter-other_setting.png) |
| ![原版书签](original-all_bookmark.png) | ![开发版书签](flutter-all_bookmark.png) |
| ![原版阅读记录](original-read_record.png) | ![开发版阅读记录](flutter-read_record.png) |
| ![原版文件管理](original-file_manage.png) | ![开发版文件管理](flutter-file_manage.png) |
| ![原版关于](original-about.png) | ![开发版关于](flutter-about.png) |

## 规则菜单和帮助

| 原版 v1.3.1 | Flutter 开发版 |
| --- | --- |
| ![原版TXT 目录规则菜单](original-txt_toc_rule-menu.png) | ![开发版TXT 目录规则菜单](flutter-txt_toc_rule-menu.png) |
| ![原版TXT 目录规则帮助](original-txt_toc_rule-help.png) | ![开发版TXT 目录规则帮助](flutter-txt_toc_rule-help.png) |
| ![原版替换净化菜单](original-replace_purify-menu.png) | ![开发版替换净化菜单](flutter-replace_purify-menu.png) |
| ![原版替换分组](original-replace-group.png) | ![开发版替换分组](flutter-replace-group.png) |
| ![原版替换净化帮助](original-replace_purify-help.png) | ![开发版替换净化帮助](flutter-replace_purify-help.png) |
| ![原版字典规则菜单](original-dict_rule-menu.png) | ![开发版字典规则菜单](flutter-dict_rule-menu.png) |
| ![原版字典规则帮助](original-dict_rule-help.png) | ![开发版字典规则帮助](flutter-dict_rule-help.png) |

替换净化支持按分组、未分组和名称筛选。长按拖动只调整可见规则，保留被筛掉的规则位置。三类规则均可勾选后在底部菜单中「导出所选」。「导出所选」使用系统保存窗口写入 JSON，「分享所选」使用分享面板。要复制全部规则，先全选再使用底部菜单中的「复制全部」。

## 主题设置与书源管理

| 原版 v1.3.1 | Flutter 开发版 |
| --- | --- |
| ![原版切换图标](original-launcher.png) | ![开发版切换图标](flutter-launcher.png) |
| ![原版启动界面](original-welcome_style.png) | ![开发版启动界面](flutter-welcome_style.png) |
| ![原版封面设置](original-cover_config.png) | ![开发版封面设置](flutter-cover_config.png) |
| ![原版书源排序](original-source-sort.png) | ![开发版书源排序](flutter-source-sort.png) |
| ![原版书源分组](original-source-group.png) | ![开发版书源分组](flutter-source-group.png) |
| ![原版书源菜单](original-source-more_options.png) | ![开发版书源菜单](flutter-source-more_options.png) |

在 Flutter 开发版中查看 [TXT 目录规则导入预览](preview-txt_toc_rule.png) 和 [字典规则导入预览](preview-dict_rule.png)。

## 同一本中文 TXT 的阅读对照

另见[双版长按查词、Flutter 系统朗读和 WebDAV 回放](reading/README.md)，包括词典覆盖导入、自动查询、切换标签、跨页朗读和接受云端进度后的续读。

[设备回放](https://github.com/farfarfun-read/funread-reader/actions/runs/52545019707) 使用 Flutter [3128c707](https://github.com/farfarfun-read/funread-reader/commit/3128c707) 和原版 v1.3.1。模拟器将同一个「书籍.txt」文件交给两版应用。旧版选择 Documents 保存副本，Flutter 确认导入。对照范围为首次点击区域引导、正文、菜单帮助、阅读菜单、设置编码、TXT 目录规则、目录和目录菜单。

| 原版 v1.3.1 | Flutter 开发版 |
| --- | --- |
| ![原版点击区域](original-reader-grid.png) | ![开发版点击区域](flutter-reader-grid.png) |
| ![原版正文](original-reader.png) | ![开发版正文](flutter-reader.png) |
| ![原版阅读帮助](original-reader-help.png) | ![开发版阅读帮助](flutter-reader-help.png) |
| ![原版阅读菜单](original-reader-menu.png) | ![开发版阅读菜单](flutter-reader-menu.png) |
| ![原版设置编码](original-reader-charset.png) | ![开发版设置编码](flutter-reader-charset.png) |
| ![原版选择目录规则](original-reader-rules.png) | ![开发版选择目录规则](flutter-reader-rules.png) |
| ![原版目录](original-toc.png) | ![开发版目录](flutter-toc.png) |
| ![原版目录菜单](original-toc-menu.png) | ![开发版目录菜单](flutter-toc-menu.png) |

点击区域按旧版 [dialog_click_action_config.xml](https://github.com/farfarfun-read/funread-android/blob/2c7cffd/app/src/main/res/layout/dialog_click_action_config.xml) 恢复背景和卡片透明度，明显差异像素由 23,433 降至 2,060。可在九格间移动菜单，退出时若没有菜单会恢复中间格。

按旧版 TextChapterLayout 逐行定位正文并保留段距的小数。按 TextPage.upLinesPosition 保持首行位置，标题参与底部对齐。与 [基准](https://github.com/farfarfun-read/funread-dev/tree/4db5412/docs/testing/funread-flutter/zh-CN)相比，正文明显差异像素由 31,623 降至 8,757，阅读菜单由 26,105 降至 11,580。帮助页按 dialog_text_view.xml 固定 12dp 滚动边距，阅读帮助由 31,306 降至 13,692，TXT 目录规则帮助由 30,635 降至 10,826。

两版目录均显示「前言」「第二章 渡口」「第三章 归来」，字数为 709、18、16。第一章标题仍在前言正文内。截图中两版首页均为 1/5、6.7%，纸张、字号与页脚内容可直接对照。段首均缩进两格。首页末行均止于「信」，段落基线和控件样式仍有差异。这里只核查一个 TXT 样本，未覆盖所有书籍和字体。

Flutter 回放还从目录菜单进入 TXT 目录规则，[选择「目录」](chosen-toc-rule.png)，确认后[再次查看目录](reindexed-toc.png)，首章显示「第一章 山中来信」，字数仍为 709。该操作只更新本书的章节划分。更改编码会重新解码原文件，已有正文编辑、记录越界或解码失败时会保留原目录。旧开发版导入时丢失的原始字节无法恢复。

目录菜单参考原版 [book_toc.xml](https://github.com/farfarfun-read/funread-android/blob/2c7cffd/app/src/main/res/menu/book_toc.xml) 和 [TocActivity.kt](https://github.com/farfarfun-read/funread-android/blob/2c7cffd/app/src/main/java/com/farfarfun/funread/ui/book/toc/TocActivity.kt)。文字阅读页可切换「使用替换」「加载字数」，详情页与阅读页共享这两项设置。单书和全部书签均可保存或分享 JSON 与 Markdown。

[反转目录回放](https://github.com/farfarfun-read/funread-reader/actions/runs/52545019707)使用 Flutter `3128c707`。在同一个 TXT 中先反转再恢复，选择目录规则并重新分章，再反转目录、退出、重开，点第一行。检查 SQLite 中的章节顺序、书籍配置及进度，确认首章变为「第三章 归来」。

| 原版反转目录 | Flutter 反转目录 | Flutter 重开后点第一行 |
| --- | --- | --- |
| ![原版反转](reading/original-toc-reversed.png) | ![新版反转](reading/flutter-toc-reversed.png) | ![新版首章](reading/reversed-first.png) |

两版反转后的章节顺序相同，当前章节标记不同。原版保持原序号，勾选了第一行「第三章 归来」，下方仍显示「前言(1/3)」。新版把进度和书签跟随原章节移动，勾选和下方提示都指向「前言(3/3)」。PDF、未入架详情中的临时目录、只显示部分章节的模拟追读页仅改变列表显示顺序。[API 验证](https://github.com/farfarfun-read/funread-app-engine/actions/runs/52468758359)覆盖反转后新增连载章节时按网址重定位，找不到书签所指章节时保留原目录。

原版 [TextFile.kt](https://github.com/farfarfun-read/funread-android/blob/2c7cffd/app/src/main/java/com/farfarfun/funread/model/localBook/TextFile.kt) 使用原文件字节判断是否拆分长章节。开发版按 UTF-8 副本的字节数判断，非 UTF-8 文件分段可能不同。超过 100 KiB 的章节会保留标题，将正文按换行分为带序号的章节。切换需有已选目录规则。已有正文编辑时会保留原目录。[API 往返测试](https://github.com/farfarfun-read/funread-app-engine/actions/runs/52427236573) 覆盖拆分、合并、表情、阅读进度和书签。

### 阅读界面与设置

两版均点「界面」，查看字号、字距、行距、段距和五个翻页选项，依次打开缩进、信息、边距。再次从阅读菜单点「设置」并打开屏幕超时。对照原版 [ReadStyleDialog.kt](https://github.com/farfarfun-read/funread-android/blob/2c7cffd/app/src/main/java/com/farfarfun/funread/ui/book/read/config/ReadStyleDialog.kt) 和 [pref_config_read.xml](https://github.com/farfarfun-read/funread-android/blob/2c7cffd/app/src/main/res/xml/pref_config_read.xml)。窄屏已完整显示「无动画」。组件测试还检查了字号预览、退出保存、单书翻页动画和共用布局。设置值位置、开关和复选框仍有差异。

| 操作 | 原版 v1.3.1 | Flutter |
| --- | --- | --- |
| 界面 | ![原版](reading/original-reader-style.png) | ![Flutter](reading/flutter-reader-style.png) |
| 缩进 | ![原版](reading/original-reader-indent.png) | ![Flutter](reading/flutter-reader-indent.png) |
| 信息 | ![原版](reading/original-reader-tips.png) | ![Flutter](reading/flutter-reader-tips.png) |
| 边距 | ![原版](reading/original-reader-padding.png) | ![Flutter](reading/flutter-reader-padding.png) |
| 设置 | ![原版](reading/original-reader-settings.png) | ![Flutter](reading/flutter-reader-settings.png) |
| 屏幕超时 | ![原版](reading/original-reader-timeout.png) | ![Flutter](reading/flutter-reader-timeout.png) |
| 滑动翻页阈值 | ![原版](reading/original-reader-touch-slop.png) | ![Flutter](reading/flutter-reader-touch-slop.png) |
| 自定义翻页按键 | ![原版](reading/original-reader-page-keys.png) | ![Flutter](reading/flutter-reader-page-keys.png) |
| 下一页录入 PAGE_DOWN | ![原版](reading/original-reader-page-key-recorded.png) | ![Flutter](reading/flutter-reader-page-key-recorded.png) |
| 隐藏附加区域并跟随纸张颜色 | ![原版](reading/original-reader-paper-menu.png) | ![Flutter](reading/flutter-reader-paper-menu.png) |

在「下一页按键」中按下实体翻页键，核对键值 93，点「重置」清空并确认。再关闭顶部工具栏附加区域，开启工具栏样式跟随页面，核对纸张颜色，最后恢复两个开关。阈值弹窗宽度和数字滚轮、录入框高度、亮度滑块及前一章按钮的禁用样式仍有偏差。

### 选择字体

按原版 [FontSelectDialog.kt](https://github.com/farfarfun-read/funread-android/blob/2c7cffd/app/src/main/java/com/farfarfun/funread/ui/font/FontSelectDialog.kt) 进入字体目录。两版都用系统选择器授权 Documents，读取从模拟器系统字体复制的 SampleFont.ttf。打开系统默认、衬线和等宽字体列表，返回，选自定义字体。再次打开发现同一文件已勾选，再恢复系统默认。两版字体窗口的位置和大小已对齐。标题行字重、字体基线和按钮轮廓仍有差异。自选字体按排版保存，内置字体样式全局生效。[备份测试](https://github.com/farfarfun-read/funread-app-engine/actions/runs/52533119476)覆盖不同主题字体的备份和恢复。

| 操作 | 原版 v1.3.1 | Flutter |
| --- | --- | --- |
| 选择文件夹 | ![原版](reading/original-font-folder.png) | ![Flutter](reading/flutter-font-folder.png) |
| 预览 | ![原版](reading/original-fonts.png) | ![Flutter](reading/flutter-fonts.png) |
| 系统字体 | ![原版](reading/original-font-default.png) | ![Flutter](reading/flutter-font-default.png) |
| 重新打开 | ![原版](reading/original-font-checked.png) | ![Flutter](reading/flutter-font-checked.png) |

### 主题背景和文字颜色

对照 [BgTextConfigDialog.kt](https://github.com/farfarfun-read/funread-android/blob/2c7cffd/app/src/main/java/com/farfarfun/funread/ui/book/read/config/BgTextConfigDialog.kt)。两版均长按主题，打开恢复列表，再从文字颜色进入自定义色盘和预置颜色。回放没有写入新颜色。预置色板末行的间距、图片缩略图、开关样式仍有差异。另有 [API 测试](https://github.com/farfarfun-read/funread-app-engine/actions/runs/52518042016)覆盖主题 ZIP 导出。

| 操作 | 原版 v1.3.1 | Flutter |
| --- | --- | --- |
| 编辑主题 | ![原版](reading/original-reader-background.png) | ![Flutter](reading/flutter-reader-background.png) |
| 恢复预设 | ![原版](reading/original-reader-background-presets.png) | ![Flutter](reading/flutter-reader-background-presets.png) |
| 选择颜色 | ![原版](reading/original-reader-text-color.png) | ![Flutter](reading/flutter-reader-text-color.png) |
| 预置颜色 | ![原版](reading/original-reader-palette.png) | ![Flutter](reading/flutter-reader-palette.png) |
| 选择图片 | ![原版](reading/original-reader-image-picker.png) | ![Flutter](reading/flutter-reader-image-picker.png) |
| 导入排版 | ![原版](reading/original-reader-import-picker.png) | ![Flutter](reading/flutter-reader-import-picker.png) |
| 网络导入 | ![原版](reading/original-reader-import-address.png) | ![Flutter](reading/flutter-reader-import-address.png) |

两版都按相册、系统文件、自带文件的顺序选择图片。网络导入打开时，输入法保持收起，取消后返回原面板。下列两图记录 Flutter 从自带文件选择器导入 layout.ZIP，核对样式名变为「清晨渡口」，之后恢复「温润米纸」。未向外部网站上传排版文件。

| 应用目录选择 ZIP | 导入后 |
| --- | --- |
| ![自带选择器](reading/flutter-reader-import-local.png) | ![导入结果](reading/flutter-reader-imported.png) |

### 阅读操作和正文编辑

[原版与 Flutter 开发版回放](https://github.com/farfarfun-read/funread-reader/actions/runs/52545019707)使用 `3128c707`。在同一份 TXT 上核对本书翻页动画的六个选项、模拟追读开关、日期和两项章节输入，再进入编辑内容，检查「重置」和「拷贝所有」并返回。两版在 320dp 宽度下都把起始章节和日更章数放在一行，日期和控件位置仍有偏差。编辑器应用了原版的工具栏颜色和保存图标。两版都可从编辑菜单重置为原文。开发版重置后保留编辑页面，返回后仍能操作阅读菜单。正文缩进和换行仍有差异。[新版菜单回放](https://github.com/farfarfun-read/funread-reader/actions/runs/52480146144)使用 `2ba8e412`。两版 TXT 菜单 12 项顺序一致，图片样式选择器显示 DEFAULT、FULL、TEXT、SINGLE。两版长菜单均贴右对齐并可上下滑动，勾选框和阴影仍有差异。

| 动作 | 原版 v1.3.1 | Flutter |
| --- | --- | --- |
| 阅读操作 | ![原版](reading/original-reader-actions.png) | ![Flutter](reading/flutter-reader-actions.png) |
| 图片样式 | ![原版](reading/original-reader-image-style.png) | ![Flutter](reading/flutter-reader-image-style.png) |
| 翻页动画 | ![原版](reading/original-reader-animation.png) | ![Flutter](reading/flutter-reader-animation.png) |
| 模拟追读 | ![原版](reading/original-reader-simulation.png) | ![Flutter](reading/flutter-reader-simulation.png) |
| 编辑正文 | ![原版](reading/original-reader-editor.png) | ![Flutter](reading/flutter-reader-editor.png) |
| 编辑菜单 | ![原版](reading/original-reader-editor-menu.png) | ![Flutter](reading/flutter-reader-editor-menu.png) |
| 重置正文 | ![原版](reading/original-reader-editor-reset.png) | ![Flutter](reading/flutter-reader-editor-reset.png) |

### EPUB 注音和插图

[Flutter 中文设备回放](https://github.com/farfarfun-read/funread-reader/actions/runs/52545019707)使用 `3128c707`。通过系统分享导入同一个 EPUB，逐项去掉注音和标题，再切换行内和单图。核对 SQLite 中本书的 `delTag=6`、`imageStyle=SINGLE`、`pageAnim=0` 和空的正文编辑记录。蓝色方块是测试插图。下列四图均为新版，未对原版 EPUB 作逐像素验收。图片前的末行保留自然字距，去掉注音后仍完整显示「山路」。

| 初始正文 | 去掉注音和标题 | 行内插图 | 单图居中 |
| --- | --- | --- | --- |
| ![注音](reading/flutter-epub-raw.png) | ![正文](reading/flutter-epub-tags.png) | ![行内](reading/flutter-epub-inline.png) | ![单图](reading/flutter-epub-single.png) |

## 本次对照发现的差异

- 在 320 像素宽的设备上，导入 264 条书源时底部操作已能在一行显示。书源管理的全选数量仍会换行。新版[书籍信息](books/README.md)已改为独立页面，封面文字排列、正文行距与提示框间距仍有差异。

- 两版的 TXT 目录规则均有 26 条，默认启用 12 条。开发版仍有部分规则名称提前截断，列表开关、工具栏和批量操作区的样式有差异。
- 文件管理沿用原版的系统查看操作。开发版通过 FileProvider 对选中的文件授予临时只读权限。回放检查了 TXT 文件的 Intent，未覆盖所有格式和第三方查看器。
- 主题设置与其它设置已拆分。已提供日夜配色、图标、启动图、封面与本地密码。密码用于恢复旧版账号数据，导出的 ZIP 未加密。
- 备份与恢复按原版 [pref_config_backup.xml](https://github.com/farfarfun-read/funread-android/blob/2c7cffd/app/src/main/res/xml/pref_config_backup.xml) 和 [BackupConfigFragment.kt](https://github.com/farfarfun-read/funread-android/blob/2c7cffd/app/src/main/java/com/farfarfun/funread/ui/config/BackupConfigFragment.kt) 排列，点按编辑，长按「恢复」选择本地 ZIP。新账号默认子文件夹为 `funread`，已有 Flutter 账号仍指向原目录。新账号默认勾选同步阅读进度和检查新备份，确认保存后生效。旧账号保留原同步设置。同步增强支持文字阅读页返回前台时检查进度，也会在网络恢复时检查进度。服务器备份修改时间比本地记录晚一分钟以上时提示查看，恢复仍需确认。
- 本地副本保存在应用专属目录 `files/FunReadBackups`，卸载会一并删除。选择同时备份时先写本地，再上传 WebDAV。上传失败保留本地文件。默认替换 `backup.zip`，关闭「仅保留最新备份」后按时间另存，重新开启不会删除已保存的历史文件。在「备份」中选择「本地另存 ZIP」可将副本保存在系统文件夹中，应用卸载后仍可使用。尚不支持将所选文件夹设为长期默认备份路径。
- 关于页按原版 [activity_about.xml](https://github.com/farfarfun-read/funread-android/blob/2c7cffd/app/src/main/res/layout/activity_about.xml) 和 [about.xml](https://github.com/farfarfun-read/funread-android/blob/2c7cffd/app/src/main/res/xml/about.xml) 恢复卡片与分组。项目链接和版本对应 Flutter，保留更清晰的蓝色按钮，简介换行与原版不同，未提供原版的堆转储。

上述调整在 v.0.0.3 发布代码之后提交。可查看 [v.0.0.3 发布前的中文对照](https://github.com/farfarfun-read/funread-dev/blob/e747656/docs/testing/funread-flutter/zh-CN/README.md)。
