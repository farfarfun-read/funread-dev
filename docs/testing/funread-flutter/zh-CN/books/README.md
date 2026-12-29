# 从内网书源搜索到试读、入架和换源

[中文图册](../README.md) · [中文设备回放](https://github.com/farfarfun-read/funread-app-flutter/actions/runs/52474017358) · [Flutter 版本](https://github.com/farfarfun-read/funread-app-flutter/commit/95d98593)

在同一台 320 × 640 的 Android 15 模拟器上分别安装旧版 v1.3.1 和 Flutter。两个应用共用一个临时 HTTP 服务，书源指向运行器的内网地址。测试服务仅接受指定的查询词和路径，避免命中线上不断变化的内容。

在书架点搜索，输入 `314` 后点击提交。结果应包含林舟的《山中来信314》。进入「书籍信息」，打开并取消分组，核对目录中有第二章。进入正文后返回，在「放入书架」提示中选「否」。回到详情再手动入架，确认按钮变成「删除书籍」。分别查看源变量和书籍变量，取消后打开删除提示并选「否」，书籍仍在书架。

| 步骤 | 原版 v1.3.1 | Flutter |
| --- | --- | --- |
| 导入书源 | ![原版导入书源](original-book-import.png) | ![Flutter 导入书源](flutter-book-import.png) |
| 搜索结果 | ![原版搜索结果](original-book-results.png) | ![Flutter 搜索结果](flutter-book-results.png) |
| 书籍信息 | ![原版书籍信息](original-book-details.png) | ![Flutter 书籍信息](flutter-book-details.png) |
| 分组选择 | ![原版分组选择](original-book-groups.png) | ![Flutter 分组选择](flutter-book-groups.png) |
| 目录 | ![原版目录](original-book-toc.png) | ![Flutter 目录](flutter-book-toc.png) |
| 试读 | ![原版试读](original-book-reading.png) | ![Flutter 试读](flutter-book-reading.png) |
| 退出试读 | ![原版退出试读](original-book-keep.png) | ![Flutter 退出试读](flutter-book-keep.png) |
| 已入架 | ![原版已入架](original-book-saved.png) | ![Flutter 已入架](flutter-book-saved.png) |
| 书籍菜单 | ![原版书籍菜单](original-book-menu.png) | ![Flutter 书籍菜单](flutter-book-menu.png) |
| 设置源变量 | ![原版设置源变量](original-book-source-variable.png) | ![Flutter 设置源变量](flutter-book-source-variable.png) |
| 设置书籍变量 | ![原版设置书籍变量](original-book-book-variable.png) | ![Flutter 设置书籍变量](flutter-book-book-variable.png) |
| 删除提醒 | ![原版删除提醒](original-book-delete.png) | ![Flutter 删除提醒](flutter-book-delete.png) |
| 换源候选 | ![原版换源候选](original-book-switch.png) | ![Flutter 换源候选](flutter-book-switch.png) |
| 评价书源 | ![原版评价](original-book-vote.png) | ![Flutter 评价](flutter-book-vote.png) |
| 换源菜单 | ![原版换源菜单](original-book-switch-menu.png) | ![Flutter 换源菜单](flutter-book-switch-menu.png) |
| 筛选候选 | ![原版筛选](original-book-filter.png) | ![Flutter 筛选](flutter-book-filter.png) |
| 换源后 | ![原版换源后](original-book-switched.png) | ![Flutter 换源后](flutter-book-switched.png) |

两版均能从「内网书库」手动搜到「备用书库」，给当前来源点赞，查看换源菜单，用 `888` 筛掉候选，再清空查询、切换来源。Flutter 另有清除本书缓存和编辑内容的确认。两版展开筛选时搜索框占满工具栏，右侧清除查询，键盘上方保留进度栏。截图里两版均列出两个来源，原版进度栏仍显示结果 0，Flutter 显示结果 2。书籍菜单的右边距、部分图标以及封面字形仍有差异。

## 单章换源

本轮仅在 Flutter 执行这一段。整书换源后，从第一章打开单章换源，查看另一个书源的目录，返回后选取「内网书库」第二章的正文，直接阅读替换后的第一章，再进入编辑器，返回时正文保持不变。已有本地修改时另行确认是否覆盖。测试从模拟器复制 SQLite 和日志文件，核对文件摘要，并检查书架保留「备用书库」和第一章进度。正文编辑记录只有一条，指向目标第一章 `/mirror/1`，内容为「小船在渡口停靠。」。

| 选择单章 | 直接替换后 | 进入编辑器 |
| --- | --- | --- |
| ![选择单章](flutter-single-chapter-list.png) | ![替换后](flutter-single-chapter-saved.png) | ![编辑](flutter-single-chapter-editor.png) |


[网络书阅读菜单回放](https://github.com/farfarfun-read/funread-app-flutter/actions/runs/52477099884)使用 Flutter `74b47a27`。点按离线缓存，确认弹窗显示第一章至第二章。取消后长按换源，选择单章换源并检查替换的正文和书架进度。这两张图仅记录新版。

| 离线缓存 | 长按换源 |
| --- | --- |
| ![章节范围](flutter-reader-cache-range.png) | ![换源操作](flutter-reader-change-source.png) |
