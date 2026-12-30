# 长按查词与系统朗读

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
