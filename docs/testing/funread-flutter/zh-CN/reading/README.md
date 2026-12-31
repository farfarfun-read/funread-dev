# 长按查词、系统朗读与 WebDAV 进度

[中文图册](../README.md) · [Flutter e3ba9cb7](https://github.com/farfarfun-read/funread-app-flutter/commit/e3ba9cb7) · [设备脚本](https://github.com/farfarfun-read/funread-app-flutter/blob/e3ba9cb7/.github/scripts/device.py)

## 对照 v1.3.1 长按查词

[Android 15 双版回放](https://github.com/farfarfun-read/funread-app-flutter/actions/runs/52765485494/job/163316689342)使用同一份中文 TXT。分别覆盖三个内置词典，改成指向测试机的地址，禁用海词英文，并在查词前检查两版数据库里的规则顺序、启用状态和网址。没有向公共词典发送选中文字。

| 步骤 | v1.3.1 | Flutter |
| --- | --- | --- |
| 覆盖三条规则 | ![原版覆盖提示](original-dict-replace.png) | ![新版额外显示来源和覆盖数量](flutter-dict-replace.png) |
| 长按「清晨，窗外飘着细雨」中的逗号，点「字典」 | ![原版自动查百度汉语](original-dict-first.png) | ![新版自动查百度汉语](flutter-dict-first.png) |
| 切换到海词中文 | ![原版第二条释义](original-dict-second.png) | ![新版第二条释义](flutter-dict-second.png) |

两版都只请求了 `/0?q=，` 和 `/2?q=，`，顺序一致。第一条释义保留了「详解」链接，切换后只显示「句中短暂停顿」，两次均排除了测试网页里不在提取范围内的文字。

与[调整前的回放](https://github.com/farfarfun-read/funread-app-flutter/actions/runs/52761710187/job/163306549284)相比，首个标签的差异像素从 4,587 降至 1,379，第二个标签从 4,563 降至 1,355。统计范围是同一轮的两张 320 × 640 原图，裁去顶部和底部各 24 行，计入 RGB 任一通道相差超过 32 的像素。阴影、圆角、字体和正文渲染仍存在差异。

## Flutter 系统朗读

[单独的设备回放](https://github.com/farfarfun-read/funread-app-flutter/actions/runs/52765489741/job/163316702732)安装了本地静音语音服务，验证系统接口、进度和媒体按键。合成器回报朗读范围后，正文从第 1 页跟到第 4 页。检查暂停、90 分钟定时、返回书架后续播、重新打开、标准与自定义通知、后台按段和按章切换、合成失败后的恢复以及停止。没有验证真人听感、第三方在线语音或不同厂商的后台限制。

| 跟随朗读到第 4 页 | 打开朗读面板 |
| --- | --- |
| ![跨页高亮](tts-range.png) | ![朗读控制与定时入口](tts-controls.png) |

## WebDAV 进度与重开

[Flutter 023110e5 Release 回放](https://github.com/farfarfun-read/funread-app-flutter/actions/runs/52772213054/job/163339623115)使用隔离的 HTTPS 测试服务和临时凭据。模拟云端时间快约一分钟，先取消进度提示，再接受第 3 页的位置。手动翻到第 4 页，检查带 ETag 的条件上传，强制停止并重开后仍在第 4 页。漫画移动到第二张后，上传的图片索引为 1。没有连接个人 WebDAV 服务器。

| 云端进度确认 | 重开后第 4 页 | 漫画第二张 |
| --- | --- | --- |
| ![本地第 2 页收到更新提示](dav-accept.png) | ![重开后为第 4 页](dav-text-reopened.png) | ![漫画停在第二张](dav-manga-resumed.png) |

## v.0.0.5 朗读引擎

[Android 15 双版回放](https://github.com/farfarfun-read/funread-app-flutter/actions/runs/52866474466/job/163660919579)使用 Flutter `2766008f` 的调试包。后续提交 `9f0b297e` 只改动回放脚本，分别识别原版自动补全输入框和 Flutter 编辑框。两端均打开阿里云语音登录表单，检查三个字段并取消，没有输入或提交凭据。工具栏图标、单选按钮和阴影仍有差异。

| 原版 v1.3.1 | Flutter v.0.0.5 |
| --- | --- |
| ![原版朗读引擎](original-reader-aloud-engines.png) | ![Flutter 朗读引擎](flutter-reader-aloud-engines.png) |

[组件测试](https://github.com/farfarfun-read/funread-app-flutter/blob/2766008f/test/speech_export_test.dart)使用模拟系统语音服务，检查长按「系统默认」后取消和重新选择临时音色。仅在选定时调用系统切换音色接口，本书和全局引擎设置保持不变。没有验证第三方语音服务实际音质。
