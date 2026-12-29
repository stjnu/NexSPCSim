# NexSPC Sim

**斌果 SPC 数据模拟与发送器 · NexSPC Data Simulator & Sender**

[下载 Windows 单文件 EXE · 1.1.0](https://github.com/stjnu/NexSPCSim/releases/download/v1.1.0/NexSPC.DataSimulator.exe) · [版本说明](https://github.com/stjnu/NexSPCSim/releases/tag/v1.1.0) · [中文官网](https://nexspcsim.com/zh-cn/) · [使用教程](https://nexspcsim.com/zh-cn/guides/) · [English](#english)

**NexSPC Sim** 在 Windows 上模拟测量过程。你可以只生成一个尺寸，也可以让直径、长度、温度按同一采样时间一起变化。设备到场前就能测试采集流程，指定第 50 件超差来验证报警，或按 Cpk、Ppk 目标生成统计过程控制（SPC）教学样本。

| 你要测试什么 | 选哪种输出 |
| --- | --- |
| Excel、网页表单或检验软件的录入框 | [模拟键盘](#模拟键盘)逐个输入数值，自动按 Tab 和回车 |
| 采集软件能否读懂量具发来的字节 | [串口](#串口)按设备格式发送，核对字段、精度和结束符 |
| MES、SPC 或自建系统如何接收检测数据 | [接口](#接口)按行提交 JSON，检查每次请求的回执 |
| 统计分析、教学练习、文件导入 | [Excel 与 CSV](#excel-与-csv)直接生成文件，也可复制表格 |

[**查看数据模拟能力**](#数据模拟) · [试用传动轴案例](https://nexspcsim.com/zh-cn/examples/shaft/) · [查看设备输出格式](https://nexspcsim.com/zh-cn/formats/)

[![NexSPC Sim 工作台中的直径、长度、温度、趋势和串口报文预览](https://nexspcsim.com/assets/zh-workbench.png)](https://nexspcsim.com/zh-cn/examples/shaft/)

## 先试一批数据

打开 **从模板新建 → 常用场景 → NexSPC 数据采集与质量监控案例**，点 **新建**，再点 **复制 100 行**。打开空白表格粘贴，即可按机台对比直径、长度和温度。无需连接设备或设置接口。

以案例中的第 24 次采样为例，下面四种输出使用同一组测量值。

| 采样时间 | 机台 | 直径 mm | 长度 mm | 温度 °C |
| --- | --- | ---: | ---: | ---: |
| 08:01:55 | B | 20.005 | 79.969 | 24.7 |

## 模拟键盘

**模拟键盘就是让软件代你敲键盘。** 有些量具接上电脑后，按一下测量键，读数就出现在光标所在的输入框里。NexSPC Sim 可以模拟这个过程。接收程序只要能接受普通按键，就可以先用空白表格或测试表单试一遍。

在工作台右侧的 **输出设置** 中选择 **模拟键盘**，打开自定义输出，选 **按列输入，行末回车**。以直径、长度、温度的顺序输入时，按键过程如下。

`20.005` → **Tab** → `79.969` → **Tab** → `24.7` → **Enter**

两次 Tab 把三个读数分到相邻的单元格，最后一次回车提交这一行。也可以先选 **键盘输入到 Excel · 5 行** 模板，每行只输入一个读数。

选好测试窗口，确认发送后在倒计时内点到第一个输入格。窗口失去焦点会暂停，默认全局急停键为 **Ctrl + Shift + F12**。只想生成 Excel 文件时，直接使用[文件导出](#excel-与-csv)即可。

## 串口

在 **输出设置 → 串口 RS232** 中选择端口，与接收端核对波特率、数据位、校验和停止位。可以连接实际串口，也可以让模拟器与采集程序分别打开一对虚拟串口的两端，在同一台电脑上联调。

传动轴案例的第 24 次采样通过串口发出一行文本。

```text
D=20.005,L=79.969,T=24.7<CR><LF>
```

这条报文只包含三个测量值。末尾的 `<CR><LF>` 表示回车和换行两个字节 `0D 0A`，整帧共 **26 字节**。如果接收端迟迟没有读到一整行，可以先对照报文预览和十六进制字节检查结束符。

内置 [63 种设备输出格式](https://nexspcsim.com/zh-cn/formats/)，包括 48 种按设备手册整理的格式和 15 种通用格式。可搜索品牌、型号或报文片段，也可自定义字段顺序、分隔符和结束符。实际设备和转换器的通信参数需要现场核对。

## 接口

### 通用 HTTP

向自建采集服务、MES 或 SPC 测试环境发送 JSON。可配置地址、认证、请求头和正文模板。比如接收方需要按机台保存三个数值，可以将字段组织成下面的形式。

```json
{"machine":"B","diameter":20.005,"length":79.969,"temperature":24.7}
```

在字段映射里选择变量即可查看说明和 JSON 格式示例。以长度项目 `V1` 为例，`Item.key` 输出项目编号 `"V1"`，`V1[1]` 输出第一件的读数，`V1[:]` 输出整组读数。`Attr.machine` 取本行机台。

通用 HTTP 和 NexSPC 标准接口都按**每行一次请求**发送。先发送一行核对字段、回执和实际写入结果，再设置发送间隔及行数，点 **连续发送**。一个请求要包含多个项目时，通用 HTTP 模板可使用 **遍历项目 Items**。

### NexSPC 标准接口

填写站点地址，将检测项目映射到 `item_id` 或 `rel_id`。如果接收端用 `field01` 表示机台，可把同一行的机台映射过去。程序通过 `POST /v1/import/` 提交数据。

检测时间可以跟随实际发送时间，也可以从指定时刻开始递增。例如从 08:00:00 起每 5 秒一行，同一行的三个项目共用一个检测时间。发送后可按项目查看写入、更新或跳过的记录数。

## Excel 与 CSV

**Excel（.xlsx）** 适合直接交给分析人员。设定开始时间、数据间隔和数量即可一次生成文件。例如从 08:00:00 开始，每 5 秒一次，生成 **17,280 行**，最后一行为次日 07:59:55。无需等待一天，导出也无需安装 Office。

**CSV** 适合测试文件采集程序。可指定列名、列顺序、分隔符、小数点和行尾。除了生成一个完整文件，还能按批追加或分文件写入。内置模板可以每 5 行生成一个 CSV，方便检查目录监听和连续导入。

**同一批数据可以有两种排法。** 假设每次测三个项目，每项一件，采样 100 次。

| 排法 | 一行代表什么 | 数据行数 |
| --- | --- | ---: |
| 每行一次采样 | 同一时刻的直径、长度、温度并排显示 | 100 |
| 检测值转置 | 每个读数单独一行，保留采样、项目和件号 | 300 |

调整 **预览采样数** 可以一次复制更多数据，表头另计。**重新生成** 会保留参数并换一批随机数据。转置直接影响预览和复制，导出时可在 **文件格式** 中选 **采用当前排法**，也可以按项目拆分。

## 数据模拟

下列示例可以分别试验。双击项目名称调整生成参数，右键项目设置机台差异、公式或相关性。

### 从一个读数到多个检测项目

- **单个项目**　模拟直径，均值 20 mm，标准差 0.006 mm，保留 3 位小数。每组设为 5 件，一次采样就得到 5 个读数。
- **多个项目**　同一次采样可以同时生成直径、长度和温度，分别设置单位、分布、小数位和每组件数。例如每次测 5 个直径、1 个温度，两个项目共用采样时间和机台。
- **指定分布**　正态分布适合围绕目标值波动的尺寸，均匀分布可指定上下界，对数正态分布适合只取正值且向右偏的数据。检查字段解析时也可用固定值。

### 指定 Cpk 或 Ppk 生成数据

双击正态项目，打开 **规格与能力**。假设直径规格为 19.970～20.030 mm，均值为 20.000 mm，可以先给出能力目标，由软件反推生成数据所需的波动。

| 你要模拟的情形 | 怎么设置 | 能观察到什么 |
| --- | --- | --- |
| 给定一种能力指标 | 选 **理论单目标**，设置 Cpk 或 Ppk 为 1.33 | 软件根据均值和规格反推标准差，也支持 Cp、Pp |
| 同一组内很稳定，不同组之间有变化 | 选 **理论双目标**，每组 5 件，Cpk 设 1.67，Ppk 设 1.33 | 单组内的读数比较集中，合在一起看时波动更大 |
| 希望一批教学样本的 Ppk 接近指定值 | 在有限批量模式下选 **批量样本校准**，填写 Ppk 和容差 | 软件按输出小数位重新计算样本 Ppk，报告是否达到容差 |

Cpk 看组内波动，Ppk 看总体波动。双目标模式要求 `0 < Ppk ≤ Cpk`。理论目标描述生成过程，有限样本的实测结果还会受样本量和小数位影响。批量样本校准针对 **Ppk**，适用于独立的正态项目。

### 用行属性模拟机台和班次差异

同一条产线上的两台机器，可能一台更靠近目标值，另一台偏大且波动更大。右键 **直径 → 机台 / 班次**，将 A、B 的比例设成 7 和 3，再分别设置均值偏移和标准差偏移。

| 机台 | 每行抽中概率 | 均值偏移 | 标准差偏移 | 生成直径的均值 | 标准差 |
| --- | ---: | ---: | ---: | ---: | ---: |
| A | 70% | 0 | 0 | 20.000 mm | 0.006 mm |
| B | 30% | +0.010 mm | +0.002 mm | 20.010 mm | 0.008 mm |

**每行只抽一次机台，行内所有项目共用，差异按项目分别设置。** 因此 B 机可以只影响直径，长度和温度仍用原参数。也可以增加早、中、晚班属性，模拟不同班次的差异。7∶3 是抽取概率，单批实际占比会有波动。

### 让多个项目一起变化

启用至少两个项目后，右键打开 **关联、相关性和滞后**。如果已知计算关系，选择 **关联公式**。如果只知道两个尺寸通常一起变大或变小，选择 **指定相关性**。同一个项目只能选用其中一种生成方式。

**用公式让一个项目由另一个项目生成。** 例如直径为 `v1`，长度为 `v2`。在长度上选择来源 `v1`，函数选 `X`，滞后行填 0，倍数 a 填 4，偏移 b 填 0。表达式随输入实时生成，直径为 20.005 mm 时，按这条新规则算出的长度为 80.020 mm。

| 表达式 | 含义 |
| --- | --- |
| `4 * v1` | 根据当前直径计算长度 |
| `4 * MEAN(v1)` | 每次测多件时，用这一组的直径均值计算长度 |
| `4 * MEAN(LAG(v1,2))` | 用往前数第 2 行的直径均值，模拟延迟响应 |
| `DELAY(v3,"30s")` | 按模拟时间查找 30 秒前的温度 |

**给公式叠加噪声。** 可以给计算出的长度叠加均值 0、标准差 0.01 mm 的正态噪声，让读数在计算值附近波动。也可选乘性噪声，或让噪声幅度随来源值变化。噪声支持正态、均匀和对数正态分布。

**给多个项目指定相关性。** 两个项目可以直接输入相关系数，如 `0.8` 表示倾向于同向变化，`-0.6` 表示倾向于反向变化。多选三个及以上项目，可按显示顺序填写相关矩阵，最多 64 项。参与项目需使用固定参数的正态分布，每组件数相同。可以用散点图和相关矩阵对照样本结果，有限样本的系数会围绕目标值波动。

> 在 1.0.0 的一次验证中，两个标准正态项目设定的相关系数为 **0.8**，生成 100,000 对数值后，实际样本相关系数为 **0.798725**。

### 插入异常值，测试报警和过程变化

- **定期超差**　双击直径，勾选 **定期产生异常值**。设为每 50 个值一次，规格上限 20.030 mm，超出量 0.001 mm，第 50、100、150… 件会被替换为 **20.031 mm**。每组 5 件时，第一个异常落在第 10 行的第 5 件。
- **指定异常幅度**　也可以直接填入一个异常值，或让读数偏离当前均值若干个标准差。按标准差偏移后仍可能在规格内，可用来区分过程偏移与尺寸超差。
- **连续改变过程**　在工作台打开 **过程干预**，试试 **均值上移 2σ**、**波动加倍**，再 **恢复正常**。用趋势图和直方图观察变化，也能用自相关图检查前后读数的关系。

## Windows 下载与升级

[**下载 NexSPC.DataSimulator.exe · 1.1.0**](https://github.com/stjnu/NexSPCSim/releases/download/v1.1.0/NexSPC.DataSimulator.exe) · [版本说明](https://github.com/stjnu/NexSPCSim/releases/tag/v1.1.0) · [SHA-256 校验清单](https://github.com/stjnu/NexSPCSim/releases/download/v1.1.0/SHA256SUMS.txt)

32 位和 64 位 Windows 使用同一个文件。需要 .NET Framework 4.8 或兼容运行时。程序未签名，运行前请核对 SHA-256。双击 `NexSPC.DataSimulator.exe` 即可使用，设备格式、示例和离线帮助都已内置。

升级前请保存并导出全部方案，关闭旧版。新版默认把方案保存在 `%LOCALAPPDATA%\NexSPC\DataSimulatorSender`。如果旧方案在程序旁的 `data` 目录，请保留备份，并在新版的方案菜单中选择 **导入全部方案**。

**NexSPC Sim 为闭源软件。** GitHub 自动生成的 “Source code” 压缩包仅含本仓库的产品说明。请下载上方的 EXE。模拟数据仅用于测试、教学和演示，不得作为真实检验记录或产品合格证明。

---

## English

**NexSPC Sim** generates measurement data on Windows. Use it to test a data collection system before the gauges arrive, reproduce an alarm condition or create a dataset for a statistical process control (SPC) class.

[Download the Windows EXE · 1.1.0](https://github.com/stjnu/NexSPCSim/releases/download/v1.1.0/NexSPC.DataSimulator.exe) · [Release notes](https://github.com/stjnu/NexSPCSim/releases/tag/v1.1.0) · [Website](https://nexspcsim.com/) · [Guides](https://nexspcsim.com/guides/) · [Shaft example](https://nexspcsim.com/examples/shaft/)

**Try 100 samples.** Choose **New from template → Common tasks → NexSPC data collection and quality monitoring → Create**. Click **Copy 100 rows** and paste into a blank spreadsheet. Each row includes the sampling time, machine, diameter, length and temperature. Previewing runs locally.

### Simulated keyboard

Some gauges type a reading into whichever field has focus when you press the measurement button. NexSPC Sim reproduces that behavior by sending keystrokes to a test window you select. A spreadsheet, browser form or inspection app can receive the values through its ordinary input fields.

Choose **Type across cells, Enter at row end** to send the three readings from sample 24 as `20.005` → **Tab** → `79.969` → **Tab** → `24.7` → **Enter**. For a simpler test, **Type into Excel · 5 rows** enters one reading per row. Place the cursor during the countdown. Losing focus pauses typing. The default emergency stop is **Ctrl + Shift + F12**.

### RS232 serial output

Use a physical port or connect the simulator and receiver to opposite ends of a virtual serial pair. Match the communication settings, select a [device format](https://nexspcsim.com/formats/) and inspect the bytes before sending. The catalog contains 48 formats based on device manuals and 15 generic formats.

In the shaft example, sample 24 produces `D=20.005,L=79.969,T=24.7<CR><LF>`. The final two bytes are `0D 0A`, making a 26-byte frame. The timestamp and machine ID stay in the table.

### HTTP and NexSPC APIs

**Custom HTTP** lets you configure authentication, headers and a JSON body. Select a variable to see its meaning and an example. For item `V1`, `Item.key` gives the key `"V1"`, `V1[1]` gives the first reading and `V1[:]` gives the whole group. Use `Attr.machine` for the machine on that row.

Both APIs send one request per row. Use **Loop Items** in a custom template to include multiple items. Check the first request preview and confirm that the receiver stored a test row before sending continuously.

**NexSPC import** posts to `/v1/import/`. Map each item by `item_id` or `rel_id` and, if needed, map the machine to `field01`. Use the send time or choose a starting time and a fixed interval. Review inserted, updated and skipped counts in the log.

### Excel and CSV

Generate **.xlsx** files without Office. One day at five-second intervals takes 17,280 rows and can be generated in one operation. For **CSV**, choose columns, delimiter, decimal mark and line ending. Append batches or write a separate file per batch to test a watched folder.

Copy one row per sample or one row per reading. With three single readings per sample, 100 samples become 300 rows in the second layout. Choose the file layout separately when exporting.

### Modeling measurement data

| Test scenario | How to set it up |
| --- | --- |
| Single or multiple items | Give each item its own unit, precision and subgroup size. Collect five diameters and one temperature at each timestamp. Choose a normal, uniform or lognormal distribution, or a constant. |
| Capability targets | Under **Limits and capability**, specify Cpk, Ppk, Cp or Pp for a normal model. Set both Cpk and Ppk to model within-group and overall variation, for example Cpk 1.67 and Ppk 1.33. Dual targets require `0 < Ppk ≤ Cpk`. |
| A sample close to a target Ppk | For a finite batch of independent normal readings, **Calibrate batch** checks the sample Ppk against a tolerance after rounding. Ordinary random samples can differ from theoretical targets. |
| Machines and shifts | Draw one machine for each row with weights 7 and 3. For diameter only, set machine A to a mean of 20.000 mm and SD of 0.006 mm. Give B offsets of +0.010 and +0.002 mm. Its mean becomes 20.010 mm and SD 0.008 mm. Other items can keep their original settings. |
| Formulas, lag and noise | Derive length from diameter with `4 * v1`. Use `4 * MEAN(LAG(v1,2))` for a subgroup measured two samples earlier, or `DELAY(v3,"30s")` for a time delay. Add independent noise, multiply by a random factor or vary the noise scale with another reading. |
| Correlated items | Set a coefficient for two items, or select three to 64 items and enter a correlation matrix. Use fixed normal parameters and matching subgroup sizes. A formula-generated item cannot also be assigned a correlation. |
| Outliers and process changes | With an upper limit of 20.030 mm, replace every 50th reading with 20.031 mm. For a sustained change, shift the mean by two standard deviations or double the standard deviation, then restore the original process. |

In a 1.0.0 test with a target correlation of **0.8**, the observed sample correlation was **0.798725** across 100,000 standard normal pairs.

### Download and upgrade

[**Download NexSPC.DataSimulator.exe · 1.1.0**](https://github.com/stjnu/NexSPCSim/releases/download/v1.1.0/NexSPC.DataSimulator.exe) · [Release notes](https://github.com/stjnu/NexSPCSim/releases/tag/v1.1.0) · [SHA-256 checksums](https://github.com/stjnu/NexSPCSim/releases/download/v1.1.0/SHA256SUMS.txt)

The same EXE runs on 32-bit and 64-bit Windows with .NET Framework 4.8 or a compatible runtime. The file is unsigned. Verify its SHA-256 checksum before opening it. The EXE includes device formats, examples and offline help.

Before upgrading, save and export your profiles, then close the earlier version. The default data folder is `%LOCALAPPDATA%\NexSPC\DataSimulatorSender`. If your old profiles were saved in a `data` folder next to the program, keep a backup and choose **Import all profiles** in the new version.

**NexSPC Sim is closed-source software.** GitHub’s automatic “Source code” archives contain only this product overview. Simulated measurements are for testing, training and demonstrations only. They cannot establish product conformity.

## 问题反馈 · Feedback

[提交问题 / Report an issue](https://github.com/stjnu/NexSPCSim/issues/new)

请注明软件版本、Windows 版本和复现步骤。仅使用模拟数据，隐去客户信息、接口地址和凭据。

Include the app version, Windows version and steps to reproduce. Use synthetic data and remove customer details, endpoint URLs and credentials.
