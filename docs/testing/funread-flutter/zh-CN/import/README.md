# 书源导入弹窗

[返回中文图册](../README.md) · [同机回放](https://github.com/farfarfun-read/funread-app-flutter/actions/runs/52500794567)

模拟器分别向原版 v1.3.1 和 Flutter 发送含「甲书源」「乙书源」的同一条 `funread://source/bookSource` 链接。两条均为禁用的测试书源，回放确认两条均处于选中状态后进入「自定义源分组」，最后退出并取消导入。

| 原版 v1.3.1 | Flutter 开发版 |
| --- | --- |
| ![原版导入](original-import.png) | ![开发版导入](flutter-import.png) |
| ![原版自定义分组](original-import-group.png) | ![开发版自定义分组](flutter-import-group.png) |

对照 [ImportBookSourceDialog.kt](https://github.com/farfarfun-read/funread-android/blob/2c7cffd/app/src/main/java/com/farfarfun/funread/ui/association/ImportBookSourceDialog.kt)、[列表窗口](https://github.com/farfarfun-read/funread-android/blob/2c7cffd/app/src/main/res/layout/dialog_recycler_view.xml)和[自定义分组布局](https://github.com/farfarfun-read/funread-android/blob/2c7cffd/app/src/main/res/layout/dialog_custom_group.xml)。分组名称留空时不更改，填写名称后默认替换分组，打开「添加分组」后才追加。开发版保留来源可信和覆盖数量提示，两版的书源弹窗已对齐宽度、右侧菜单和遮罩，输入框文字、阴影和开关仍有差异。

这两组弹窗没有早期基准截图，单独展示，不计入 55 组历史差异统计。

## 七类导入预览和两个菜单

[中文设备回放](https://github.com/farfarfun-read/funread-app-flutter/actions/runs/52491412261)给每个应用传入同一组配置。每个预览都核对了条目名称和 1/1 的初始状态，点「取消全选」后核对 0/1，再取消导入。这里验证预览与选择操作。完整入库和重启核对另见[源中心记录](../README.md)。

书源菜单提供「选中新增源」「选中更新源」和三项保留选项。订阅源只显示三项保留选项。书源、订阅源和在线朗读按更新时间判断是否有更新，替换规则即使内容改变也需要手动选中。脚本或覆盖操作会显示提醒。普通检索词、页码、朗读文本和语速占位符可直接预览。相对上一轮，字典规则的明显差异像素从 18,002 降至 2,725，在线朗读从 16,877 降至 1,989，自定义分组从 8,684 降至 6,320。

| 操作 | 原版 v1.3.1 | Flutter |
| --- | --- | --- |
| 书源 | ![原版书源](original-import-bookSource.png) | ![Flutter 书源](flutter-import-bookSource.png) |
| 书源菜单 | ![原版书源菜单](original-import-bookSource-menu.png) | ![Flutter 书源菜单](flutter-import-bookSource-menu.png) |
| 订阅源 | ![原版订阅源](original-import-rssSource.png) | ![Flutter 订阅源](flutter-import-rssSource.png) |
| 订阅源菜单 | ![原版订阅源菜单](original-import-rssSource-menu.png) | ![Flutter 订阅源菜单](flutter-import-rssSource-menu.png) |
| 替换规则 | ![原版替换规则](original-import-replaceRule.png) | ![Flutter 替换规则](flutter-import-replaceRule.png) |
| TXT 目录规则 | ![原版TXT 目录规则](original-import-textTocRule.png) | ![Flutter TXT 目录规则](flutter-import-textTocRule.png) |
| 字典规则 | ![原版字典规则](original-import-dictRule.png) | ![Flutter 字典规则](flutter-import-dictRule.png) |
| 在线朗读 | ![原版在线朗读](original-import-httpTTS.png) | ![Flutter 在线朗读](flutter-import-httpTTS.png) |
| 主题 | ![原版主题](original-import-theme.png) | ![Flutter 主题](flutter-import-theme.png) |


## 网络导入

[中文回放](https://github.com/farfarfun-read/funread-app-flutter/actions/runs/52500128450)从四个管理页分别打开「网络导入」，核对地址输入和取消操作。它们与从浏览器链接直接进入的预览窗口分开记录。

| 入口 | 原版 v1.3.1 | Flutter |
| --- | --- | --- |
| 书源管理 | ![原版书源管理](original-source-network.png) | ![Flutter 书源管理](flutter-source-network.png) |
| TXT 目录规则 | ![原版TXT 目录规则](original-txt_toc_rule-network.png) | ![Flutter TXT 目录规则](flutter-txt_toc_rule-network.png) |
| 替换净化 | ![原版替换净化](original-replace_purify-network.png) | ![Flutter 替换净化](flutter-replace_purify-network.png) |
| 字典规则 | ![原版字典规则](original-dict_rule-network.png) | ![Flutter 字典规则](flutter-dict_rule-network.png) |
