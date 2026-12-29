# 简体中文书源搜索回放

[返回两版界面对照](../README.md) · [GitHub Actions 设备回放](https://github.com/farfarfun-read/funread-app-flutter/actions/runs/52453024827)

## 内网 HTTP 订阅

模拟器通过 `http://10.0.2.2` 访问运行器本机临时端口。应用导入「内网订阅」后从订阅页打开，服务端拒绝携带 Cookie 或 Authorization 的请求。脚本确认出现[内网书单](private-http-feed.png)。这一步覆盖了 Android 内网明文访问，未模拟真实 VPN 隧道。

## 输入后点击搜索

设备从书架打开搜索，在「多分组/书源」中选中为回放导入的测试书源，输入 `1` 后点「搜索」。该书源读取源中心公开的精选目录，脚本检查结果中同时包含「精选实测书源」和「第 1 批」，然后打开详情。这一步检查按钮、请求、解析和页面跳转。公开目录不会按查询词筛选。

| 搜索范围 | 点击搜索后的结果 | 打开详情 |
| --- | --- | --- |
| ![搜索范围](search-scope.png) | ![搜索结果](search-results.png) | ![详情](search-details.png) |

## 真实中文书源

新安装的应用只导入精选包中的飞卢移动站。通过 Android 文本分享传入「青春」，确认搜索后检查输入框之外的结果，打开第一项，核对独立详情页的「放入书架」「阅读」、作者、来源、最新章节和目录，滚动后检查[简介](live-search-intro.png)没有残留的 `##展开收起`。该站使用 GB18030。结果会随站点变化，未逐站验证整个精选包。[早期回放第一次运行](https://github.com/farfarfun-read/funread-app-flutter/actions/runs/52436152597/attempts/1)曾提示「书源脚本执行失败或超出限制」，复跑成功，具体原因未确定。

| 搜索「青春」 | 第一本书的详情 |
| --- | --- |
| ![真实搜索](live-search-results.png) | ![真实详情](live-search-details.png) |

Flutter 组件测试另用「青春」检查点击搜索后的进度与无启用书源时的提示，用「雪」检查键盘提交及编辑后忽略旧请求。[同一内网书源的双版本截图](../books/README.md)展示了搜索结果、书籍信息、分组、目录、试读和入架提示。
