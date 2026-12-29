# 书源导入弹窗

[返回中文图册](../README.md) · [同机回放](https://github.com/farfarfun-read/funread-app-flutter/actions/runs/52437338291)

模拟器分别向原版 v1.3.1 和 Flutter 发送含「甲书源」「乙书源」的同一条 `funread://source/bookSource` 链接。两条均为禁用的测试书源，回放确认两条均处于选中状态后进入「自定义源分组」，最后退出并取消导入。

| 原版 v1.3.1 | Flutter 开发版 |
| --- | --- |
| ![原版导入](original-import.png) | ![开发版导入](flutter-import.png) |
| ![原版自定义分组](original-import-group.png) | ![开发版自定义分组](flutter-import-group.png) |

对照 [ImportBookSourceDialog.kt](https://github.com/farfarfun-read/funread-app/blob/2c7cffd/app/src/main/java/com/farfarfun/funread/ui/association/ImportBookSourceDialog.kt)、[列表窗口](https://github.com/farfarfun-read/funread-app/blob/2c7cffd/app/src/main/res/layout/dialog_recycler_view.xml)和[自定义分组布局](https://github.com/farfarfun-read/funread-app/blob/2c7cffd/app/src/main/res/layout/dialog_custom_group.xml)。分组名称留空时不更改，填写名称后默认替换分组，打开「添加分组」后才追加。开发版保留来源可信和覆盖数量提示，列表高度、遮罩和输入框样式仍有差异。

这两组弹窗没有早期基准截图，单独展示，不计入 55 组历史差异统计。
