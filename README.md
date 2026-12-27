# Pro Sight PA

[产品官网](https://pro-sight-pa.pages.dev/) · [下载 v0.4.6 Beta](https://github.com/yeweihang413-hue/Pro-Sight-PA/releases/tag/v0.4.6) · [更新记录和测试结果](CHANGELOG.md) · [反馈](https://github.com/yeweihang413-hue/Pro-Sight-PA/issues)

面向现场扩声的独立 Mac 工具。左右同步扫频，在九个听众位置采集响应，比较覆盖差异并为 PA 输出生成最多六段参数均衡建议。本仓库用于发布安装包和文档。

![九点测量界面，使用模拟数据](coverage.png)

## 中文使用说明

解压下载包后打开 **Pro Sight PA.app**。适用于 Apple 芯片 Mac，构建目标 macOS 14 及以上，本机签名，未公证。旧版窗口不会自动升级。

## 麦克风响应补偿（可选）

在「扫频校准」选好声卡和 MIC 通道，启动检查前点「导入…」。只使用与麦克风序列号、测量朝向匹配的**频率响应**。没有可靠文件时保留「未补偿」，不要套用其他麦克风的曲线。软件不内置 ARC 麦克风的专属数据。

文件为 UTF-8 纯文本，按频率递增排列。第一列为 Hz，第二列为麦克风响应 dB，可选第三列相位会被忽略。用空格、制表符或逗号分隔，使用小数点，注释以 #、* 或分号开头。至少 3 行，覆盖 40 Hz 至 16 kHz，文件不超过 1 MB。程序以 1 kHz 为基准，按对数频率插值，从实测幅度减去响应偏差。若厂商提供的是已反向的补偿增益，请勿直接导入。

补偿用于扫频幅度、频响对比与 EQ 建议。输入电平检查、底噪、RTA、相位和延迟均保持原始基准。程序只随测点保存重采样后的响应，不保存文件名。更换声卡或 MIC 通道后需重新导入。保存第一点后本轮补偿锁定，恢复测点会恢复同一份补偿。更换麦克风时请重新开始一轮。

## 正常校准流程

以下按 Scarlett 4i4、测量麦接 In 2、调音台播放立体声测试信号的方式说明。校准安排在空场调试时段，演出期间选择「现场监听」。

1. **备份并接线**　先在调音台保存场景，调低 PA 输出。Scarlett 左右主输出分别接调音台的两个线路输入，组成左右立体声，检查声像、增益与输出路由。让扫频经过要校准的实际 PA 输出链。避免两个通道都居中重复叠加。保留分频、保护滤波和限幅器。测量麦接声卡 In 2，按麦克风说明配置供电。关闭测量麦直通监听，确保它不送至主扩、返听及播放通道。
2. **设置信号**　选「扫频校准」。输入、输出均选 Scarlett 4i4，参考 REF 选「内置扫频」，MIC 选 In 2。建议用 48 kHz。核对立体声通道显示 L 1 + R 2。只需选声卡，程序使用设备首选立体声通道，设备未报告时使用第 1、2 路。左右逐采样同步，其他软件通道填零。没有立体声输出的设备不可扫频。
3. **在中间试扫**　把麦克风固定在观众区中央，置于实际听众耳高。用默认每路 −36 dBFS 起步。确认现场可播放测试音，点「启动电平检查」和「试扫一次」。一次对数扫频从 20 Hz 到 20 kHz，发声 4 秒，含留白约 5.25 秒。先确认音箱和处理器支持此频段。测试不可替代声压计，数字电平达标不代表现场声压安全。
4. **调整电平后锁定设置**　以右侧 MIC 扫频峰值为准，目标为 −24 至 −10 dBFS，可瞄准 −18 dBFS。信号偏低时先查路由和话放，尽量降低环境噪声。不要为解锁而盲目提高 PA 音量。通过后 30 秒内点「进入测量」。整个测量及复测过程保持麦克风朝向、高度、话放增益、测试信号电平、PA 音量和路由一致。
5. **测量九个位置**　按前、中、后各排的左、中、右选取有代表性的座位。先选与麦克风实际位置对应的卡片，再点「扫频测量」。每点自动扫三次，约 16 秒。保持静止，等绿色「已完成」和计数更新。移动麦克风后选下一张卡片或「下一待测」，再开始扫频。试扫不计入九点。失败时排除干扰后重测，已存位置须确认覆盖，新结果合格才会替换。
6. **分析**　「频响」便于比较音色，「电平」保留增益差，覆盖热图按各点相对于中位数的电平着色。绿色曲线是当前测量，橙色是多点中位数，蓝色是目标，白色是校正预测。仅局部座位异常时，先查朝向、遮挡和覆盖；左右同时播放测得的是全系统合成响应，无法凭它区分某只音箱的问题。
7. **校正**　至少三个合格点才拟合 EQ，建议测齐九点后再决定。可先看「平直」，按用途试听「讲道」「敬拜」「音乐」，或自定义倾斜。先选择「导出 CSV → EQ 参数」，人工核对频率、增益和 Q。内置参考不写入调音台。在静音状态下将合理的参数应用到实际驱动 PA 的左右输出，如已正确路由的立体声 Matrix，保持两侧一致，不覆盖分频或保护滤波。已有系统校正时应评估叠加效果。
8. **复测**　点「保留 A，开始复测」，将之前的实测曲线保留为 A。用相同的测点、朝向、增益和音量记录 B。选择已完成的同一位置，点「复测对比」或「IR / 对比」比较前后。最后以实际讲道和音乐走场试听。确认改善后另存新场景，保留原场景以便回退。

## 数据保存

灰色待测、蓝色测量中、绿色已完成、红色测量失败。重测失败仍显示上次有效结果。界面中的清空会删除本轮 A/B 测点和对应的本机备份。

合格测点自动保存至最近一轮本机备份。重新打开时先接回原声卡，在停止状态点「恢复上次测点」，核对输出和增益后重新试扫。恢复不播放声音。首次合格的新测点会替换上一轮备份。若提示备份未更新，请勿退出。已有测点时，重测失败也会更新备份，保留原记录。

## 导出测点数据

完成一个测点后即可选择「导出 CSV → 测点频响与 A/B 差值」。每个位置列出 120 个频带。首次测量在 A 列，保留基线后复测的数据在 B 列。B 减 A 为正表示该频带增益上升。无效或未测的数据留空，差值仅在两次均有效时显示。重测失败时，表格会标记保留的旧值。比较时请保持位置、增益与参考一致。

首次启动时，如已有旧版备份，仅复制其中兼容的全系统立体声测点。新版使用独立文件，不改动旧版原备份。

## 参考与监听

- **内置扫频**　只需要测量麦。按频带比较 MIC 与数字扫频的功率，结果包括整个输出链与测量麦的响应。支持幅度频响、覆盖、A/B 和 EQ 导出。没有同步时间基准，不显示相位、相干度、IR 或声学延迟。
- **外部 REF**　如需相位、IR 和相干度，可把待测输出处理前的一路同步电参考接到同一声卡的另一输入，例如 In 1。REF 选实际收到扫频的通道，不可把该输入再路由到播放通道。左右同步测试只用一路参考，切勿把两路输出直接短接。MIC 和 REF 都须通过检查。
- **现场监听**　仅监视输入。单通道选「无 · RTA」，双通道可使用正在播放的同步节目信号作为参考。禁用扫频、保存测点和调音台控制。实时相关峰可能来自反射。

## 判定与限制

试扫时检查扫频频率轨迹、首尾频段、至少 2 秒累计匹配和至少 20 dB 的信噪比。总体底噪取每遍开始的 250 ms。内置参考另用前 350 ms 的 Hann 窗估计各频带噪声功率，按窗能量折算，并限制窄带干扰对相邻频带的补偿。正式测点 MIC 峰值允许在 −60 至 −3 dBFS 之间，三遍峰值差应小于 3 dB。过载停播受设备和缓冲延迟影响，不能保证防止模拟过载或听力损伤。

分析范围 40 Hz–16 kHz，约 1/12 倍频程。内置参考剔除重复差大于 3 dB 或总功率不高于估计背景功率 11 倍的频带。外部参考逐频点计算 H1 和相干度，相干度低于 0.80 不纳入 EQ。有效频带约需达到 72%。频响以 200 Hz–4 kHz 的中位数归一化。即使导入响应文件也不能测绝对 SPL。

至少三分之二测点存在共同峰值才建议衰减。最多六段，每段不超过 4 dB。目标预设只作试用起点，预测须复测确认。外部参考的 IR 图显示首个显著峰与最强峰，不能保证首峰就是直达声。时间窗仅改变对比图，不改动原始测点或 EQ 建议。

## 可选设备控制

仅外部同步参考且已停止采集时可写入 EQ。Midas M32 适配器使用局域网 IPv4 和 UDP 10023。先保存场景，静音 PA，核对设备、矩阵和联动。先只读检查，再确认写入。仅支持 EQ 已开启且六段均为 PEQ、增益全零的矩阵。检测到最强峰比首峰晚超过 1 ms 时会禁用建议写入。备份按本机、IP 和矩阵号区分，恢复会覆盖后续人工调整。网络中断可能部分生效，请保持静音并核对调音台。实体固件尚未验证。

## English guide

Pro Sight PA is a standalone stereo PA measurement tool with a Chinese interface. This repository distributes binaries and documentation. Download the ZIP and verify it against SHA256SUMS.txt. Requires Apple silicon and macOS 14 or later. This beta uses an ad hoc signature and has no Apple notarization. macOS may block it.

1. Save the console scene. Work in an empty venue with PA gain down. Route stereo outputs through the system under test. Keep the measurement microphone out of all playback sends and direct monitoring.
2. Choose the interface, MIC input and stereo output. Use the built-in sweep for magnitude measurements. Optionally import a matching microphone response in Hz and dB, relative to 1 kHz. Do not load inverse EQ. A synchronous electrical reference on the same input device is required for phase, impulse response and delay.
3. Start the input check and run a trial sweep. Aim for a MIC peak near −18 dBFS within the −24 to −10 dBFS range. This is a digital level, not SPL. Enter measurement within 30 seconds of passing.
4. Sample nine representative seats at ear height. Each position uses three sweeps. Keep gain, orientation and routing fixed. Review shared peaks, export EQ parameters as CSV and check proposed cuts against existing output filters. Keep protection filters intact.
5. Keep A as the baseline, then repeat at the same seats for B. Verify by listening. Built-in reference mode never writes EQ. Optional console control has only been tested against a simulator.

After the first saved seat, use 导出 CSV to export frequency responses. A holds the original measurement and B the retest. B minus A is available only when both readings pass the quality check. Empty cells indicate missing or rejected data.
