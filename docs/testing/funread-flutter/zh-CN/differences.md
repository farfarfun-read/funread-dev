# 中文截图逐页差异

[查看并排截图和回放环境](README.md) · [调整前的截图](https://github.com/farfarfun-read/funread-dev/tree/4db5412/docs/testing/funread-flutter/zh-CN)

每组均在相同设备配置下比较原版 v1.3.1 和 Flutter 开发版。去掉上下各 24 像素的系统栏，按原始位置比较 RGB，不缩放、不移动、不遮挡。任一通道有变化的像素计入「全部差异」，任一通道的绝对差值超过 32 的像素计入「明显差异」。后者用于区分轻微颜色变化和更醒目的差异，不能作为验收通过线。按本轮明显差异从多到少排列。宽屏取样面积为 412 × 844，其余为 320 × 592。

文字移动一两个像素就能使大批像素变化。空页面的差异通常小于有内容的页面。动态内容、截图时机和控件状态也会影响结果。像素数无法表明功能是否一致。

| 页面 | 截图 | 调整前明显差异 | 本轮明显差异 | 本轮全部差异 |
| --- | --- | ---: | ---: | ---: |
| 正文 | [原版](original-reader.png) · [开发版](flutter-reader.png) | 31,623 | 31,623 | 42,177 |
| TXT 目录规则帮助 | [原版](original-txt_toc_rule-help.png) · [开发版](flutter-txt_toc_rule-help.png) | 30,635 | 26,530 | 81,016 |
| 阅读菜单 | [原版](original-reader-menu.png) · [开发版](flutter-reader-menu.png) | 26,105 | 26,105 | 53,955 |
| 阅读帮助 | [原版](original-reader-help.png) · [开发版](flutter-reader-help.png) | 31,306 | 24,954 | 75,358 |
| 点击区域 | [原版](original-reader-grid.png) · [开发版](flutter-reader-grid.png) | 23,433 | 23,433 | 189,046 |
| 隐私政策 | [原版](original-privacy.png) · [开发版](flutter-privacy.png) | 22,032 | 22,076 | 55,373 |
| 切换图标 | [原版](original-launcher.png) · [开发版](flutter-launcher.png) | 20,318 | 20,318 | 158,495 |
| 帮助 | [原版](original-help.png) · [开发版](flutter-help.png) | 25,155 | 19,828 | 69,717 |
| 主题设置 | [原版](original-theme_setting.png) · [开发版](flutter-theme_setting.png) | 17,858 | 17,858 | 30,754 |
| 设置编码 | [原版](original-reader-charset.png) · [开发版](flutter-reader-charset.png) | 21,638 | 16,148 | 145,985 |
| 关于 | [原版](original-about.png) · [开发版](flutter-about.png) | 15,451 | 15,451 | 35,166 |
| 其它设置 | [原版](original-other_setting.png) · [开发版](flutter-other_setting.png) | 14,563 | 14,563 | 29,182 |
| 本地密码 | [原版](original-local-password.png) · [开发版](flutter-local-password.png) | 14,030 | 14,030 | 39,225 |
| 书架布局 | [原版](original-shelf-layout.png) · [开发版](flutter-shelf-layout.png) | 13,940 | 13,940 | 49,702 |
| 封面设置 | [原版](original-cover_config.png) · [开发版](flutter-cover_config.png) | 13,060 | 13,060 | 25,790 |
| 大字体 · 我的 | [原版](original-large-my.png) · [开发版](flutter-large-my.png) | 18,129 | 12,477 | 28,587 |
| 启动界面 | [原版](original-welcome_style.png) · [开发版](flutter-welcome_style.png) | 11,746 | 11,746 | 24,817 |
| 书架菜单 | [原版](original-shelf-menu.png) · [开发版](flutter-shelf-menu.png) | 11,511 | 11,511 | 40,247 |
| 备份与恢复 | [原版](original-backup_restore.png) · [开发版](flutter-backup_restore.png) | 12,391 | 11,018 | 25,092 |
| 字典规则帮助 | [原版](original-dict_rule-help.png) · [开发版](flutter-dict_rule-help.png) | 11,467 | 10,297 | 53,125 |
| 书源排序 | [原版](original-source-sort.png) · [开发版](flutter-source-sort.png) | 8,793 | 8,793 | 38,000 |
| TXT 目录规则菜单 | [原版](original-txt_toc_rule-menu.png) · [开发版](flutter-txt_toc_rule-menu.png) | 8,068 | 8,068 | 37,286 |
| 替换净化帮助 | [原版](original-replace_purify-help.png) · [开发版](flutter-replace_purify-help.png) | 8,230 | 6,977 | 50,900 |
| 选择目录规则 | [原版](original-reader-rules.png) · [开发版](flutter-reader-rules.png) | 6,957 | 6,957 | 94,268 |
| 目录菜单 | [原版](original-toc-menu.png) · [开发版](flutter-toc-menu.png) | 6,909 | 6,909 | 32,811 |
| 夜间 · 我的 | [原版](original-night-my.png) · [开发版](flutter-night-my.png) | 10,864 | 6,783 | 20,083 |
| 书源菜单 | [原版](original-source-more_options.png) · [开发版](flutter-source-more_options.png) | 6,563 | 6,563 | 32,179 |
| 字典规则菜单 | [原版](original-dict_rule-menu.png) · [开发版](flutter-dict_rule-menu.png) | 6,110 | 6,110 | 30,747 |
| 书源分组 | [原版](original-source-group.png) · [开发版](flutter-source-group.png) | 5,902 | 5,902 | 32,677 |
| 宽屏 · 我的 | [原版](original-wide-my.png) · [开发版](flutter-wide-my.png) | 15,469 | 5,601 | 27,459 |
| 替换净化菜单 | [原版](original-replace_purify-menu.png) · [开发版](flutter-replace_purify-menu.png) | 5,157 | 5,157 | 28,803 |
| TXT 目录规则 | [原版](original-txt_toc_rule.png) · [开发版](flutter-txt_toc_rule.png) | 4,834 | 4,834 | 20,306 |
| 搜索菜单 | [原版](original-search-menu.png) · [开发版](flutter-search-menu.png) | 4,711 | 4,680 | 27,140 |
| 替换分组 | [原版](original-replace-group.png) · [开发版](flutter-replace-group.png) | 3,966 | 3,966 | 23,436 |
| 我的 | [原版](original-my.png) · [开发版](flutter-my.png) | 9,843 | 3,899 | 20,264 |
| 大字体 · 书架 | [原版](original-large-home.png) · [开发版](flutter-large-home.png) | 3,460 | 3,460 | 9,821 |
| 字典规则 | [原版](original-dict_rule.png) · [开发版](flutter-dict_rule.png) | 2,869 | 2,869 | 11,784 |
| 大字体 · 订阅 | [原版](original-large-rss.png) · [开发版](flutter-large-rss.png) | 2,844 | 2,844 | 12,132 |
| 夜间 · 订阅 | [原版](original-night-rss.png) · [开发版](flutter-night-rss.png) | 2,439 | 2,439 | 10,073 |
| 宽屏 · 订阅 | [原版](original-wide-rss.png) · [开发版](flutter-wide-rss.png) | 2,300 | 2,300 | 12,670 |
| 目录 | [原版](original-toc.png) · [开发版](flutter-toc.png) | 2,134 | 2,134 | 8,579 |
| 订阅 | [原版](original-rss.png) · [开发版](flutter-rss.png) | 1,995 | 1,995 | 11,104 |
| 大字体 · 发现 | [原版](original-large-discovery.png) · [开发版](flutter-large-discovery.png) | 1,731 | 1,731 | 8,162 |
| 书源管理 | [原版](original-book_source_manage.png) · [开发版](flutter-book_source_manage.png) | 1,601 | 1,601 | 6,750 |
| 替换净化 | [原版](original-replace_purify.png) · [开发版](flutter-replace_purify.png) | 1,423 | 1,423 | 6,824 |
| 夜间 · 书架 | [原版](original-night-home.png) · [开发版](flutter-night-home.png) | 1,256 | 1,256 | 6,164 |
| 搜索 | [原版](original-search.png) · [开发版](flutter-search.png) | 1,095 | 1,079 | 5,473 |
| 书签 | [原版](original-all_bookmark.png) · [开发版](flutter-all_bookmark.png) | 1,015 | 1,015 | 4,178 |
| 夜间 · 发现 | [原版](original-night-discovery.png) · [开发版](flutter-night-discovery.png) | 868 | 868 | 5,741 |
| 宽屏 · 书架 | [原版](original-wide-home.png) · [开发版](flutter-wide-home.png) | 820 | 820 | 7,795 |
| 宽屏 · 发现 | [原版](original-wide-discovery.png) · [开发版](flutter-wide-discovery.png) | 814 | 814 | 7,987 |
| 阅读记录 | [原版](original-read_record.png) · [开发版](flutter-read_record.png) | 799 | 799 | 5,071 |
| 文件管理 | [原版](original-file_manage.png) · [开发版](flutter-file_manage.png) | 796 | 796 | 16,899 |
| 书架 | [原版](original-home.png) · [开发版](flutter-home.png) | 450 | 450 | 6,505 |
| 发现 | [原版](original-discovery.png) · [开发版](flutter-discovery.png) | 440 | 440 | 6,476 |
