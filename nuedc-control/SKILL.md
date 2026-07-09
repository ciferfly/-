---
name: nuedc-control
description: 全国大学生电子设计竞赛控制类项目工作流。用于学习和拆解用户提供的电赛扩展资料，分析控制类题目，选择稳健方案，规划 MCU 固件和硬件联调，设计 PID/状态机/控制环，准备测试记录和报告材料，或协调 MSPM0、STM32、外设驱动、编译、烧录、调试、串口监控、静态分析等已有嵌入式 skills。
---

# 电赛控制类

把这个 skill 作为电赛控制类项目的总入口。它的目标是让 Codex 先读题、先做稳定保底方案、逐步验证硬件，再冲加分项。

不要在这里重复底层平台细节。MCU 配置、编译、烧录、调试、串口日志、外设驱动和静态检查应交给对应的本地 skills。

## 核心规则

从当前题目原文、官方通知、器件清单和本地工程文件开始。凡是依赖当年规则、赛区通知或指定器件的信息，如果工作区没有资料，必须先从官方来源核实，再做规则相关判断。

当用户发送扩展版资料、器件手册、赛题补充说明、往年方案、代码包、调试日志或图片/PDF 时，先学习资料再回答方案。读取 `references/material-learning.md`，按“清点文件 -> 分类 -> 分块提取 -> 建立索引 -> 标注可信度 -> 按任务调用”的流程处理。

遇到“帮我做今年控制电赛”这类模糊请求时，先整理项目简报：

1. 比赛年份、赛区或专题赛，以及是否已有题目原文。
2. 测评目标、硬性约束、加分项、禁止假设和交付物。
3. 硬件平台：MCU/开发板、传感器、执行器、驱动板、电源、调试器、串口/日志工具。
4. 能稳定得分的保底方案。
5. 从模块联调到最终测评复现的验证顺序。

## 工作流

0. 接收并学习资料。
   - 用户发送资料、附件、工程包、图片、PDF、日志或多文件目录时，先读取 `references/material-learning.md`。
   - 先列出资料清单和类型，再提取可复用事实。不要把未经核实的资料直接当成规则。
   - 需要把资料长期沉淀到索引或 skill 时，读取 `references/knowledge-quality.md` 做质量门禁。
   - 后续任务需要某部分资料时，只加载相关摘要或原文片段，不把无关资料全部塞进上下文。

1. 阅读题目并提取评分逻辑。
   - 用户提供题目、通知、评分表、器件清单，或要求拆题时，读取 `references/problem-analysis.md`。
   - 用户要求赛前器件清单分析、押题准备或题型预测时，读取 `references/material-prediction.md`。
   - 用户要求历年题目对比或相似题检索时，读取 `references/problem-index.md`。
   - 分清必做项和加分项。优先选择能完成、能测量、能稳定得分的保底方案。

2. 选择技术路线。
   - 根据本地证据选择 MCU 和工具链，不凭偏好选择。
   - 用户要求多个方案、方案对比或保底/加分路线时，读取 `references/solution-template.md`。
   - 遇到 TI MSPM0 / CCS / Keil / SysConfig / DriverLib，调用 `mspm0-ccs`。
   - 遇到 STM32 CubeMX HAL 工程，调用 `stm32-hal-development`。
   - 遇到 PlatformIO、CMake、Keil、IAR 编译，调用对应 `build-*` skill。
   - 如果任务包含编译 + 烧录 + 监控/调试流水线，调用 `workflow`。

3. 设计控制架构。
   - 需要 PID、串级环、滤波、状态机、限幅、前馈、校准和安全保护时，读取 `references/control-patterns.md`。
   - 写代码前先定义控制周期、数据路径、执行器命令范围、饱和行为和急停行为。
   - ISR 保持短小。除非现有工程已经这么设计，否则解析、日志和慢决策不要放进硬实时路径。

4. 逐步联调硬件。
   - 需要电源、接线、电机、编码器、IMU、超声、舵机、视觉和现场排障时，读取 `references/hardware-debug.md`。
   - 添加或适配外部模块时，调用 `peripheral-driver`。
   - 先确认电源、地线、逻辑电平、使能脚、上拉、UART TX/RX、编码器相位、PWM 极性和复用引脚，再怀疑固件。

5. 分阶段实现和验证。
   - 阶段 1：编译并烧录一个最小可用固件。
   - 阶段 2：单独验证每个传感器和执行器。
   - 阶段 3：低功率开环运动或输出测试。
   - 阶段 4：一次只闭合一个控制环，并使用保守限幅。
   - 阶段 5：复现官方测评动作并记录结果。
   - 用 `serial-monitor` 观察日志和参数。代码稳定后用 `static-analysis` 做赛前检查。

6. 准备比赛交付材料。
   - 需要接线表、参数表、测试记录、风险清单和报告材料时，读取 `references/test-report.md`。
   - 记录实际参数，而不是预期参数。保留影响最终设计的测试条件和失败案例。

## 平台分流

编辑工程前先按这些规则分流：

- `mspm0-ccs`：MSPM0G3507、MSPM0L1306、TI SysConfig、DriverLib、CCS、CCS Theia、Keil MSPM0 布局、OpenOCD MSPM0 工程，或大概率使用 TI MSPM0 的电赛任务。
- `stm32-hal-development`：STM32CubeMX、HAL handle、`.ioc`、`MX_*_Init` 或 STM32 BSP 结构。
- `peripheral-driver`：外部传感器、显示屏、存储器、电机/舵机辅助板、IMU、编码器芯片、超声模块，或适配开源 BSP。
- `build-keil`、`build-iar`、`build-cmake`、`build-platformio`：通过现有工程入口编译。
- `flash-jlink`、`flash-keil`、`flash-openocd`、`debug-jlink`、`debug-gdb-openocd`：只有在物理调试器和后端明确后才烧录或调试。
- `serial-monitor`：识别串口、抓取日志、发送测试帧或查看运行遥测。
- `memory-analysis`：分析 `.map`、ELF、RAM/Flash 压力或符号体积增长。
- `static-analysis`：赛前代码冻结前运行 C/C++ 静态检查或 MISRA 倾向检查。

## 比赛取向

优先可靠，不优先炫技：

- 先做能得分的保底方案。保底方案被测出来之后，再增加复杂度。
- 尽量提供可见遥测：串口日志、参数回显、状态显示或 LED/错误码。
- 给错误参数、电机卡死、传感器丢失、烧录/调试失败保留人工恢复路径。
- 把硬件当成系统的一部分：电源完整性、机械间隙、传感器安装和布线噪声往往比代码更关键。
- 区分“固件能编译”和“硬件行为已验证”。只有观察到相关物理行为，或明确说明验证止步位置，才能说任务完成。

## 参考文件选择

只读取当前步骤需要的参考文件：

- `references/problem-analysis.md`：官方通知、题目拆解、评分、约束、方案取舍和保底规划。
- `references/material-learning.md`：用户持续发送扩展资料时的清点、分类、拆解、索引、可信度标注和按需调用流程。
- `references/material-prediction.md`：赛前器件清单分析、题型预测和通用准备优先级。
- `references/problem-index.md`：历年题目索引格式、标签规则和相似题检索。
- `references/solution-template.md`：稳健/创新/折中三方案输出模板和比较矩阵。
- `references/knowledge-quality.md`：资料写入索引或 skill 前的来源、去重、冲突、复现性和时效性门禁。
- `references/control-patterns.md`：PID/串级控制、滤波、状态机、时序、安全保护和参数整定。
- `references/hardware-debug.md`：接线、电源、电机、传感器、执行器和现场排障。
- `references/mspm0-route.md`：2026 年前后 TI/MSPM0 电赛路线，以及何时交给 `mspm0-ccs`。
- `references/test-report.md`：测试记录、验收流程、报告素材和赛前检查。

## 输出格式

做设计或排障时，给出：

1. 当前已知事实和缺失事实。
2. 推荐保底方案。
3. 硬件/软件模块划分。
4. 分步骤验证顺序。
5. 可能影响现场得分的风险。

做代码工作时，只做最小相关改动，运行合适的编译或验证，并准确说明硬件验证停在什么层级。
