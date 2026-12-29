# IKEA BILRESA — Amazon Alexa 控制映射

[English / README](../README.md)

2026 年 12 月 29 日，对一台通过 Matter 与 Alexa 配对的 IKEA BILRESA 滚轮遥控器进行了测试。Alexa 显示十个编号遥控器条目，通过实际操作确认了其中九个。

| 所选组（LED） | 按下中央按钮 | 顺时针（向上） | 逆时针（向下） |
| --- | ---: | ---: | ---: |
| 1 | 7 | 5 | 6 |
| 2 | 9 | 1 | 4 |
| 3 | 3 | 10 | 2 |

数字代表 Alexa 给条目分配的顺序编号，而不是 Matter 端点 ID。第八个条目的功能尚未确认，请勿仅根据此指南将其删除。

## 设置 Alexa 例程

按照 IKEA 说明通过 Matter 配对遥控器。选择一个组并查看 LED。在 Alexa 应用中打开「更多」→「例程」→「+」，选择相应编号的智能家居设备作为触发条件。如果可用，选取按钮的单次按压事件。先设置无害的测试动作，例如让 Alexa 读出编号。按一次中央按钮或将滚轮转动一格，等待后重复验证。确认后重命名条目，再分配所需操作。

意大利语 Alexa 界面中已验证的示例：第 3 个遥控器 →「Pulsante Sinistra」（左按钮）→「Pressione singola」（单次按压），对应第 3 组的中央按钮。其余八个条目的具体子菜单标签未记录。长按、双击及连续调光均未经验证。

这是单台遥控器和单个 Alexa 配置的实测结果。安装环境、重新配对、固件或应用版本（未记录）可能导致顺序不同。请自行验证映射。本项目独立于 IKEA 和 Amazon，并非官方文档。欢迎通过 Issues 报告差异，请勿发布配对代码、序列号或个人信息。

[GitHub Issues](https://github.com/51m00/ikea-bilresa-alexa-mapping/issues) · [IKEA manual](https://www.ikea.com/it/it/manuals/bilresa-telecomando-bianco-smart-rotella-di-scorrimento__AA-2668729-2-2.pdf) · [Amazon Alexa routines](https://digprjsurvey.amazon.com/csad/help/node/G2PYLKJN3XVZ55EQ)
