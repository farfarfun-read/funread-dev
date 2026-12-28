# 趣读 Android 简体中文界面对照

[GitHub Actions 设备回放](https://github.com/farfarfun-read/funread-app-flutter/actions/runs/52275760303) 在同一台 Android 15 模拟器上安装原版 v1.3.1 和 Flutter 开发版 [7322fa3e](https://github.com/farfarfun-read/funread-app-flutter/commit/7322fa3e2c25099d620732c29f114bf8127e6113)。系统语言为简体中文，屏幕为 320 × 640，密度为 mdpi。下图为两版首次安装后的日间界面，保留原始截图，系统时间和网络图标随拍摄时刻变化。

## 四个首页

| 原版 v1.3.1 | Flutter 开发版 |
| --- | --- |
| ![原版书架](original-home.png) | ![开发版书架](flutter-home.png) |
| ![原版发现](original-discovery.png) | ![开发版发现](flutter-discovery.png) |
| ![原版订阅](original-rss.png) | ![开发版订阅](flutter-rss.png) |
| ![原版我的](original-my.png) | ![开发版我的](flutter-my.png) |

设备脚本比较了四个底栏按钮的中文标签、顺序、边界和选中状态。四个按钮均宽 80、高 50，顶部位于 y=566。其余视觉细节由人工对照。订阅名称换行、图标边缘、主题选项、Web 服务开关和设置分隔线仍有差异。这里没有覆盖夜间、电子墨水屏、大字体、不同屏宽以及所有二级页面。

## 精选书源导入

从「订阅 → FunRead 源中心 → 精选书源 → 汇总导入页」进入第 1 批，点击「FunRead 导入」，确认下载后选择「仅新增」。

| 源中心网页 | 导入预览 | 重启后进入「我的 → 书源管理」 |
| --- | --- | --- |
| ![网页导入按钮](center-batch.png) | ![导入前选中 265 条](center-review.png) | ![重启后有 265 条，当前未勾选任何条目](center-managed.png) |

本次预览为 265 条，覆盖 0 条。强制停止应用后，脚本读取 SQLite 及其预写日志，核对书源表中有 265 条。重新启动后，两次反选使底栏计数从 0/265 变为 265/265，再回到 0/265。输入不存在的书源名后列表为空，清除筛选恢复 265 条。线上清单会更新，回放以当次预览数量为准。此检查未逐一验证各站的搜索、登录、目录和正文解析。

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

### 本次对照发现的差异

- 两版的 TXT 目录规则均有 26 条，默认启用 12 条。开发版仍有部分规则名称提前截断，列表开关、工具栏和批量操作区的样式有差异。
- 开发版空书源列表、空书签列表增加了提示。文件管理使用应用专属目录，文件通过系统分享面板打开，原版使用打开文件的系统操作。
- 主题设置与其它设置已拆分。图标切换、字体选择和开关样式仍有差异，原版的部分颜色设置与本地密码入口仍缺失。
- 备份与恢复的操作顺序和 WebDAV 设置布局仍不同。关于页的产品标识、按钮换行和项目链接列表仍不同。
