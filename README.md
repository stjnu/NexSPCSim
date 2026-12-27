# NexSPC Sim

**NexSPC Data Simulator & Sender** · 斌果SPC数据模拟与发送器

[下载 Windows 版](https://nexspcsim.com/zh-cn/download/) · [中文官网](https://nexspcsim.com/zh-cn/) · [Download for Windows](https://nexspcsim.com/download/) · [English](#english)

用模拟测量数据调试采集程序、验证设备报文，或准备统计过程控制（SPC）教学样本。没有连接量具时，也可以在 Windows 上本地预览和导出数据。

[![NexSPC Sim 工作台，显示传动轴的直径、长度、温度、趋势和串口报文预览](https://nexspcsim.com/assets/zh-workbench.png)](https://nexspcsim.com/zh-cn/examples/shaft/)

## 从一根传动轴开始

- **复制 100 行数据**　打开“从模板新建”，选择“NexSPC 数据采集与质量监控案例”。新建后点击“复制 100 行”，即可把采样时间、直径、长度、温度和机台粘贴到表格。
- **核对一条报文**　打开“传动轴 · 综合检测”，在工作台点“设置输出”。对照[传动轴样例](https://nexspcsim.com/zh-cn/examples/shaft/)检查字段顺序、精度和结束符。预览不会向外发送数据。
- **选择输出方式**　可导出 CSV 或 Excel，也可通过 RS232 串口、模拟键盘、通用 HTTP 或 NexSPC 标准接口发送到指定的测试目标。

[设备输出格式库](https://nexspcsim.com/zh-cn/formats/) · [使用教程](https://nexspcsim.com/zh-cn/guides/) · [版本记录](https://nexspcsim.com/zh-cn/download/releases/) · [SHA-256 校验值](https://nexspcsim.com/files/SHA256SUMS.txt)

**NexSPC Sim 是闭源软件。** 本仓库提供产品介绍、官方下载入口和问题反馈。模拟数据仅用于测试、教学与演示，不得作为实际检测记录或产品合格证明。

## English

NexSPC Sim generates measurement data on Windows for testing data acquisition software and teaching statistical process control. Preview readings and device messages locally without connecting a gauge.

- **Try 100 samples.** Choose **New from template → NexSPC data collection and quality monitoring → Create**. Click **Copy 100 rows** to paste the timestamps, shaft measurements and machine IDs into a spreadsheet.
- **Check a message.** Open **Shaft · Inspection** and choose **Set output**. Compare the field order, precision and line ending with the [shaft example](https://nexspcsim.com/examples/shaft/). Previewing sends nothing.
- **Choose an output.** Export CSV or Excel files, or send readings to a test destination via RS232, simulated keystrokes, HTTP or the NexSPC import API.

[Website](https://nexspcsim.com/) · [Device formats](https://nexspcsim.com/formats/) · [Guides](https://nexspcsim.com/guides/) · [Release notes](https://nexspcsim.com/download/releases/) · [SHA-256 checksums](https://nexspcsim.com/files/SHA256SUMS.txt)

**NexSPC Sim is closed-source software.** This repository provides product information, official download links and an issue tracker. Simulated readings are for testing, training and demonstrations only. They cannot establish product conformity.

## 问题反馈 · Feedback

[提交问题 / Report an issue](https://github.com/stjnu/NexSPCSim/issues/new)

请注明软件版本、Windows 版本和复现步骤。请使用模拟数据，隐去客户信息、接口地址和密钥。

Include the app version, Windows version and steps to reproduce. Use synthetic data and remove customer details, endpoint URLs and credentials.
