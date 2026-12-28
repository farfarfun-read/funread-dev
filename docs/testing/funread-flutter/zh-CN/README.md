# 趣读 Android 简体中文界面对照

[GitHub Actions 设备回放](https://github.com/farfarfun-read/funread-app-flutter/actions/runs/52346113714) 在同一台 Android 15 模拟器上安装原版 v1.3.1 和 Flutter 开发版 [09e9f078](https://github.com/farfarfun-read/funread-app-flutter/commit/09e9f078)。系统语言为简体中文，屏幕为 320 × 640，密度为 mdpi。下图为两版首次安装后的日间界面，保留原始截图，系统时间和网络图标随拍摄时刻变化。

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

设备脚本比较了四个底栏按钮的中文标签、顺序、边界和选中状态。四个按钮均宽 80、高 50，顶部位于 y=566。其余视觉细节由人工对照。订阅名称换行、图标边缘、主题选项、Web 服务开关和设置分隔线仍有差异。这里没有覆盖夜间、电子墨水屏、大字体、不同屏宽以及所有二级页面。

## 书架和搜索

| 原版 v1.3.1 | Flutter 开发版 |
| --- | --- |
| ![原版书架菜单](original-shelf-menu.png) | ![开发版书架菜单](flutter-shelf-menu.png) |
| ![原版书架布局](original-shelf-layout.png) | ![开发版书架布局](flutter-shelf-layout.png) |
| ![原版搜索](original-search.png) | ![开发版搜索](flutter-search.png) |
| ![原版搜索菜单](original-search-menu.png) | ![开发版搜索菜单](flutter-search-menu.png) |

## 精选书源导入

从「订阅 → FunRead 源中心 → 精选书源 → 汇总导入页」进入第 1 批，点击「FunRead 导入」，确认下载后选择「仅新增」。

| 源中心网页 | 导入预览 | 重启后进入「我的 → 书源管理」 |
| --- | --- | --- |
| ![网页导入按钮](center-batch.png) | ![导入前选中 265 条](center-review.png) | ![重启后有 265 条，当前未勾选任何条目](center-managed.png) |

导入预览会等书源入库成功后才关闭。写入时不能重复提交，失败后可保留编辑和勾选重试。本次预览为 265 条，覆盖 0 条。强制停止应用后，脚本读取 SQLite 及其预写日志，逐文件比对设备端 SHA-256 并运行 SQLite 快速完整性检查，核对书源表中有 265 条。重新启动后，先全选再反选使底栏计数从 0/265 变为 265/265，再回到 0/265。输入不存在的书源名后列表为空，清除筛选恢复 265 条。脚本随后为所有书源[添加临时分组](center-group.png)并移除，再次强制停止应用，按网址逐条核对所有分组与操作前相同。线上清单会更新，回放以当次预览数量为准。此检查未逐一验证各站的搜索、登录、目录和正文解析。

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

替换净化支持按分组、未分组和名称筛选。长按拖动只调整可见规则，保留被筛掉的规则位置。三类规则均可勾选后在底部菜单中「导出所选」。开发版通过系统分享面板发送 JSON，原版可选择导出文件。要复制全部规则，先全选再使用底部菜单中的「复制全部」。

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

[设备回放](https://github.com/farfarfun-read/funread-app-flutter/actions/runs/52347093590) 使用 Flutter [09e9f078](https://github.com/farfarfun-read/funread-app-flutter/commit/09e9f078) 和原版 v1.3.1。模拟器将同一个「书籍.txt」文件交给两版应用。旧版选择 Documents 保存副本，Flutter 确认导入。对照范围为首次点击区域引导、正文、菜单帮助、阅读菜单、设置编码、TXT 目录规则和目录。

| 原版 v1.3.1 | Flutter 开发版 |
| --- | --- |
| ![原版点击区域](original-reader-grid.png) | ![开发版点击区域](flutter-reader-grid.png) |
| ![原版正文](original-reader.png) | ![开发版正文](flutter-reader.png) |
| ![原版阅读帮助](original-reader-help.png) | ![开发版阅读帮助](flutter-reader-help.png) |
| ![原版阅读菜单](original-reader-menu.png) | ![开发版阅读菜单](flutter-reader-menu.png) |
| ![原版设置编码](original-reader-charset.png) | ![开发版设置编码](flutter-reader-charset.png) |
| ![原版选择目录规则](original-reader-rules.png) | ![开发版选择目录规则](flutter-reader-rules.png) |
| ![原版目录](original-toc.png) | ![开发版目录](flutter-toc.png) |

两版目录均显示「前言」「第二章 渡口」「第三章 归来」，字数为 709、18、16。第一章标题仍在前言正文内。截图中两版首页均为 1/5、6.7%，纸张、字号与页脚内容可直接对照。段首均缩进两格。首页末行均止于「信」，段落基线和控件样式仍有差异。这里只核查一个 TXT 样本，未覆盖所有书籍和字体。

Flutter 回放还在阅读菜单的 TXT 目录规则中[选择「目录」](chosen-toc-rule.png)，确认后[再次查看目录](reindexed-toc.png)，首章显示「第一章 山中来信」，字数仍为 709。该操作只更新本书的章节划分。更改编码会重新解码原文件，已有正文编辑、记录越界或解码失败时会保留原目录。旧开发版导入时丢失的原始字节无法恢复。

## 本次对照发现的差异

- 两版的 TXT 目录规则均有 26 条，默认启用 12 条。开发版仍有部分规则名称提前截断，列表开关、工具栏和批量操作区的样式有差异。
- 文件管理沿用原版的系统查看操作。开发版通过 FileProvider 对选中的文件授予临时只读权限。回放检查了 TXT 文件的 Intent，未覆盖所有格式和第三方查看器。
- 主题设置与其它设置已拆分。已提供日夜配色、图标、启动图、封面与本地密码。密码用于恢复旧版账号数据，导出的 ZIP 未加密。
- 备份与恢复按原版 [pref_config_backup.xml](https://github.com/farfarfun-read/funread-app/blob/2c7cffd/app/src/main/res/xml/pref_config_backup.xml) 和 [BackupConfigFragment.kt](https://github.com/farfarfun-read/funread-app/blob/2c7cffd/app/src/main/java/com/farfarfun/funread/ui/config/BackupConfigFragment.kt) 排列，点按编辑，长按「恢复」选择本地 ZIP。新账号默认子文件夹为 `funread`，已有 Flutter 账号仍指向原目录。新账号默认勾选同步阅读进度和检查新备份，确认保存后生效。旧账号保留原同步设置。同步增强支持文字阅读页返回前台时检查进度，也会在网络恢复时检查进度。服务器备份修改时间比本地记录晚一分钟以上时提示查看，恢复仍需确认。
- 本地副本保存在应用专属目录 `files/FunReadBackups`，卸载会一并删除。选择同时备份时先写本地，再上传 WebDAV。上传失败保留本地文件。默认替换 `backup.zip`，关闭「仅保留最新备份」后按时间另存，重新开启不会删除已保存的历史文件。尚不支持像原版那样自由选择备份路径。
- 关于页按原版 [activity_about.xml](https://github.com/farfarfun-read/funread-app/blob/2c7cffd/app/src/main/res/layout/activity_about.xml) 和 [about.xml](https://github.com/farfarfun-read/funread-app/blob/2c7cffd/app/src/main/res/xml/about.xml) 恢复卡片与分组。项目链接和版本对应 Flutter，保留更清晰的蓝色按钮，简介换行与原版不同，未提供原版的堆转储。

上述调整在 v.0.0.3 发布代码之后提交。可查看 [v.0.0.3 发布前的中文对照](https://github.com/farfarfun-read/funread-dev/blob/e747656/docs/testing/funread-flutter/zh-CN/README.md)。
