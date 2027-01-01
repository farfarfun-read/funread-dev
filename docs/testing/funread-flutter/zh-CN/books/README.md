# 从内网书源搜索到试读、入架和换源

[中文图册](../README.md) · [中文设备回放](https://github.com/farfarfun-read/funread-app-flutter/actions/runs/52535910825/job/162543262330) · [综合验证](https://github.com/farfarfun-read/funread-app-flutter/actions/runs/52535910825) · [Flutter 版本](https://github.com/farfarfun-read/funread-app-flutter/commit/f9e9d0c2)

本轮换源回放、组件测试、Android 构建及浏览器对照均通过。组件测试还核对整书编辑只重搜已修改的来源、单章编辑返回后重搜全部候选、评分后立即重排、删除当前源时查找同类型候选及失败后继续手选。

在同一台 320 × 640 的 Android 15 模拟器上分别安装旧版 v1.3.1 和 Flutter。两个应用共用一个临时 HTTP 服务，书源指向运行器的内网地址。测试服务仅接受指定的查询词和路径，避免命中线上不断变化的内容。

在书架点搜索，输入 `314` 后点击提交。结果应包含林舟的《山中来信314》。进入「书籍信息」，打开并取消分组，核对目录中有第二章。进入正文后返回，在「放入书架」提示中选「否」。原版回到详情再手动入架。Flutter 在试读期间先短按换源，切至[备用书库](flutter-preview-switch.png)，拒绝入架后核对详情页仍为该来源。再次试读，切回内网书库，确认入架。两版的详情按钮都变成「删除书籍」。分别查看源变量和书籍变量，取消后打开删除提示并选「否」，书籍仍在书架。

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
| 长按来源 | ![原版长按来源](original-book-switch-actions.png) | ![Flutter 长按来源](flutter-book-switch-actions.png) |
| 删除源提醒 | ![原版删除源提醒](original-book-switch-delete.png) | ![Flutter 删除源提醒](flutter-book-switch-delete.png) |
| 置顶后 | ![原版置顶](original-book-switch-top.png) | ![Flutter 置顶](flutter-book-switch-top.png) |
| 评价书源 | ![原版评价](original-book-vote.png) | ![Flutter 评价](flutter-book-vote.png) |
| 换源菜单 | ![原版换源菜单](original-book-switch-menu.png) | ![Flutter 换源菜单](flutter-book-switch-menu.png) |
| 切换分组 | ![原版切换分组](original-book-switch-groups.png) | ![Flutter 切换分组](flutter-book-switch-groups.png) |
| 加载字数 | ![原版加载字数](original-book-switch-words.png) | ![Flutter 加载字数](flutter-book-switch-words.png) |
| 筛选候选 | ![原版筛选](original-book-filter.png) | ![Flutter 筛选](flutter-book-filter.png) |
| 换源后 | ![原版换源后](original-book-switched.png) | ![Flutter 换源后](flutter-book-switched.png) |

两版均能从「内网书库」手动搜到「备用书库」，给当前来源点赞，查看换源菜单，用 `888` 筛掉候选，再清空查询、切换来源。Flutter 只在切换会丢失本地章节编辑或原书籍变量时额外确认。同名书籍可以有不同作者。开启「校验作者」才根据原书作者筛选。两版展开筛选时搜索框占满工具栏，右侧清除查询，键盘上方保留进度栏。长按「备用书库」可置顶、置底、编辑源、禁用源、删除源。两版均打开删除确认框，点「否」后候选仍在。置顶后「备用书库」移至第一行，置底后移回第二行。两版在置顶、置底后均保留「当前进度 2 / 2」。原版底栏有时会在列表更新前记录结果数，这次显示为 0，Flutter 显示可见的 2 条。通过「分组」切至「中文小说」再回到「全部书源」。两版均加载了最后一章的字数。在这组截图中，长按菜单宽度均为 196 dp，分组菜单先列「备用小说」再列「中文小说」，作者显示为「林舟」，最后一章显示 10 字。菜单阴影和部分行高仍有差异。响应时间和进度栏最后完成的书源会随请求的完成顺序变化。此样本的书籍菜单均为 11 行，顶边在 y=76。新版的单书离线、搜索与导出移到长按「阅读」，也可在书架进入离线缓存。两版封面首列都是「山中来信3」，第二列是「14」。字间距、阴影和工具栏标题截断位置仍有差异。

## 单章换源

整书换源后，两版从第一章长按「换源」，选择「单章换源」。打开右上角菜单核对八项文案，开启「校验作者」后再关闭。长按第一行可以看到置顶、置底、编辑源、禁用源和删除源。进入「内网书库」的目录，第一章高亮并带勾。收起目录，长按「内网书库」置顶，禁用「备用书库」。两版都只剩一行「内网书库」，底栏保留当前书源名。重新展开时，两版都没有再次请求目录。Flutter 还从「书源管理」重新启用「备用书库」，返回后核对两条候选的顺序。选取第二章的正文，阅读位置仍为第一章。

| 操作 | v1.3.1 | Flutter |
| --- | --- | --- |
| 选择书源 | ![原版书源](original-single-chapter-sources.png) | ![新版书源](flutter-single-chapter-sources.png) |
| 单章菜单 | ![原版单章菜单](original-single-chapter-menu.png) | ![新版单章菜单](flutter-single-chapter-menu.png) |
| 长按候选 | ![原版长按候选](original-single-chapter-actions.png) | ![新版长按候选](flutter-single-chapter-actions.png) |
| 展开目录 | ![原版目录](original-single-chapter-list.png) | ![新版目录](flutter-single-chapter-list.png) |
| 禁用当前来源 | ![原版禁用](original-single-chapter-disabled.png) | ![新版禁用](flutter-single-chapter-disabled.png) |
| 替换后 | ![原版替换后](original-single-chapter-saved.png) | ![新版替换后](flutter-single-chapter-saved.png) |

Flutter 额外模拟正文返回 HTTP 404，脚本读取到「书源请求失败（HTTP 404）」。[失败后的候选](flutter-single-chapter-error.png)仍可点击。服务恢复后重新选择，打开[正文编辑器](flutter-single-chapter-editor.png)，返回时正文保持不变。已有本地修改时另行确认是否覆盖。脚本从模拟器复制 SQLite 和日志文件，核对文件摘要并检查书架保留「备用书库」和第一章进度。正文编辑记录只有一条，指向目标第一章 `/mirror/1`，内容为「小船在渡口停靠。」。

应用重启后，回放再从「单章换源」删除当前书源。原版单章列表点删除会直接执行，新版保留删除确认。找到可用的同类型来源后，新版另行[提醒换源将清除本地章节修改](flutter-single-chapter-replace-book.png)。确认后整书切回「内网书库」，打开第一章并核对正文。

## 网络书阅读菜单

[同一台中文设备回放](https://github.com/farfarfun-read/funread-app-flutter/actions/runs/52535910825/job/162543262330)使用 Flutter `f9e9d0c2`。对照旧版 `book_read_refresh.xml`、`book_read_change_source.xml` 和 `ReadBookViewModel.kt`。两版均长按刷新，查看离线缓存区间，再长按换源。两版的长按菜单均靠右，使用原版图标，阴影仍有差异。两版均有章节名、网址和来源按钮，新版网址隐藏请求选项、查询参数和片段。两版来源菜单均在工具栏下方展开。新版还检查了单章换源后点书名，进入详情再点「阅读」，仍然打开第一章的替换正文。

| 操作 | v1.3.1 | Flutter |
| --- | --- | --- |
| 点书名 | ![原版详情](original-reader-info.png) | ![新版详情](flutter-reader-info.png) |
| 点书源 | ![原版书源](original-reader-source.png) | ![新版书源](flutter-reader-source.png) |
| 长按章节网址 | ![原版打开方式](original-reader-browser.png) | ![新版打开方式](flutter-reader-browser.png) |
| 长按刷新 | ![原版刷新](original-reader-refresh.png) | ![新版刷新](flutter-reader-refresh.png) |
| 离线缓存 | ![原版缓存](original-reader-cache-range.png) | ![新版缓存](flutter-reader-cache-range.png) |
| 长按换源 | ![原版换源](original-reader-change-source.png) | ![新版换源](flutter-reader-change-source.png) |

Flutter 额外检查了「刷新之后章节」包含当前章。测试服务将第一章改成「雨停后，渡船又捎来一封信。」后，[刷新后的页面](flutter-reader-refreshed.png)显示新正文。切换图片样式后可查看[网络插图](flutter-reader-network-image.png)。替换单章后再查看 SQLite，缓存中仍是刷新后的文字，手动替换在独立的编辑记录中。书源和进度没有改变。[API 验证](https://github.com/farfarfun-read/funread-app-engine/actions/runs/52480461737)覆盖了来源已变更时事务回滚和保留编辑记录。


[换源数据验证](https://github.com/farfarfun-read/funread-app-engine/actions/runs/52501463294)覆盖带序言的新目录、章节序号改写、作者前缀、书签重定位、跨类型提示和临时试读状态。原版参考 [BookHelp.getDurChapter](https://github.com/farfarfun-read/funread-android/blob/2c7cffd/app/src/main/java/com/farfarfun/funread/help/book/BookHelp.kt)。换源后保留阅读位置。若书签在新目录中无法可靠定位，开发版中止换源并保留原书。

## 换源偏好与备份

[Flutter c065bd59 验证](https://github.com/farfarfun-read/funread-app-flutter/actions/runs/52536828872)包含 404 项测试和 55 项设备检查。设备上分别做了原版备份导入 Flutter、Flutter 导出原版 ZIP 后恢复到原版。设置测试核对了「校验作者」「加载字数」「加载详情页」「加载目录」、搜索范围和换源分组的往返。搜索选中单个分组会影响换源分组，换源分组不会改写搜索范围。单个书源的地址和按书名、作者记录的赞踩不随这些偏好迁移，恢复时保留本机的评分。

## 在线正文和旧缓存中的空格

[Flutter 7cab7ebc 设备回放](https://github.com/farfarfun-read/funread-app-flutter/actions/runs/52716859202/job/163152587561)从测试书源刷新三段正文。每段开头有八个 `&amp;nbsp;`。随后把旧版会留下的八个 `&nbsp;` 写入模拟器的测试缓存，停用章节地址并重启应用。两次读取的无障碍正文均为每段缩进两个全角空格、段间一个空行，重开没有再次访问章节，库中旧缓存原文未变。本次两张图的像素差异仅在状态栏。测试未使用实际用户的书源或书库。

| 刷新在线正文 | 离线重开旧缓存 |
| --- | --- |
| ![在线刷新后的三段正文](flutter-online-spaces.png) | ![断网重开旧缓存后的三段正文](flutter-legacy-spaces.png) |

### 夜间第 2 页

[Flutter 6b4a952d 回放](https://github.com/farfarfun-read/funread-app-flutter/actions/runs/52778024637/job/163366601542)分别用 `&amp;nbsp;`、`&amp;amp;amp;nbsp;`、`&amp;amp;#xA0;` 连续八次作为段首。在线刷新后读到三段文字，每段缩进两个全角空格。停用章节地址后重启，旧缓存读出的文字和画面与刷新时一致，原文仍保存在数据库中。

夜间用同样三段测试文字重复组成 36 段旧缓存。离线打开，按 Page Down 到第 2 页，三种写法都恢复为正常缩进，未重新请求章节。样本来自本机测试服务，未使用读者的书源响应或私人书库。

![夜间离线翻至第二页](flutter-night-legacy-spaces.png)

### Android 7.0 最低版本

[同一提交 beab920d 的 x86_64 Release 检查](https://github.com/farfarfun-read/funread-app-flutter/actions/runs/52856731512/job/163634944924)在 API 24 模拟器上导入测试书源，搜索「314」并试读。第一章开头含八个 `&amp;nbsp;`。入架后强停应用，清空测试站点的所有页面，再从书架打开。请求记录中第一章只出现一次，首次试读和重开的两张 320 × 640 截图像素相同。测试忽略无障碍文本中的自动换行，仍逐字核对两个全角空格和整句话。

![Android 7 离线重开正文](flutter-api24-offline.png)
