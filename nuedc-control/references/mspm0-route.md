# MSPM0 路线

当电赛任务使用或可能使用 TI MSPM0、SysConfig、DriverLib、CCS/CCS Theia、Keil 或 TI 提供的竞赛板卡时，使用这个参考文件。

## 比赛背景

2026 年前后的电赛专题赛资料中，官方 TI 相关通知把 MSPM0G3507、MSPM0L1306 等 MSPM0 器件列为重要处理器平台。涉及当年指定器件时，应以官方通知或本地赛题资料为准。

项目中出现以下信息时，编辑固件前先调用 `mspm0-ccs`：

- MSPM0G3507、MSPM0L1306、LP_MSPM0G3507 或 TI MSPM0。
- SysConfig、`system.syscfg`、`.syscfg`、`ti_msp_dl_config.c` 或 `ti_msp_dl_config.h`。
- 以 `DL_` 开头的 DriverLib API。
- CCS、CCS Theia、Keil MSPM0 示例、DSLite、UniFlash、XDS110、J-Link、CMSIS-DAP 或 OpenOCD MSPM0。

## 职责边界

`nuedc-control` 负责：

- 题目拆解。
- 保底和加分策略。
- 控制架构。
- 硬件验证顺序。
- 测试和报告材料。

`mspm0-ccs` 负责：

- SysConfig 源文件规则。
- 生成文件边界。
- DriverLib 命名和生成初始化函数拼写。
- Keil/CCS/CMake/OpenOCD 工程形态。
- 调试器探测和 MSPM0 烧录/调试注意事项。
- 本地 MSPM0 示例和辅助脚本。

不要凭记忆复制 MSPM0 引脚、IRQ 或生成宏名。通过 `mspm0-ccs` 读取本地生成头文件和工程文件。

## 推荐 MSPM0 工程流程

新建或修改 MSPM0 电赛固件时：

1. 识别工程入口：
   - `.syscfg` 或 `system.syscfg`。
   - 生成的 `ti_msp_dl_config.h`。
   - 活跃的 `main.c`、`empty.c` 或应用源码目录。
   - Keil `.uvprojx`、CCS 工程文件，或 CMake/OpenOCD 文件。
2. 可用时运行 `mspm0-ccs` 的 SysConfig/工程静态检查。
3. 确认时钟、引脚、外设实例、中断和生成初始化函数。
4. 只修改最小相关的 SysConfig 和应用代码。
5. 通过现有工具链编译。
6. 只有在调试器/后端明确后才烧录。
7. 捕获串口遥测或调试证据来证明控制行为。

## 外设默认建议

以下只是起点建议；本地工程和官方题目约束优先：

- 控制定时器：根据被控对象速度选择 1 ms 到 10 ms 周期中断或调度 tick。
- UART 遥测：默认 115200 baud 或更高，但要证明可靠；日志要降采样。
- 电机 PWM：频率按驱动板和电机选择，不猜。
- ADC 采样：使用已知周期触发或调度；避免高频环中的阻塞读取。
- I2C 传感器：检查上拉、总线速度、地址和超时处理。
- 编码器：优先使用硬件定时器/捕获/正交解码；否则 ISR 要短。

引脚、PWM 频率、ADC 参考、UART 实例、定时器实例和中断优先级等重要值，先询问或检查，不要擅自选择。

## 适合控制项目的固件结构

小型比赛工程通常可以这样组织：

```text
app/
  app_main.c        // 状态机和顶层调度
  control.c/.h      // PID、滤波、限幅、控制更新
  board_io.c/.h     // 对 DriverLib/SysConfig 名称做薄封装
  telemetry.c/.h    // 串口日志和参数命令
```

不要把这个结构强加给已有工程。除非小范围抽取能明显降低风险，否则保留用户现有结构。

对生成式 MSPM0 工程，不要手改生成代码。用户逻辑放在可编辑源码中，并使用 `ti_msp_dl_config.h` 中的生成名称。

## 调试和烧录注意事项

烧录或调试前：

- 探测已连接调试器。
- 确认工程后端与物理调试器匹配。
- 不要根据板名默认 J-Link、XDS110、CMSIS-DAP 或 ST-Link。
- SysConfig 警告要和编译成功分开报告。
- 除非用户明确要求，不做破坏性解锁/恢复操作。
- 断点和寄存器检查可能暂停实时控制硬件。

如果没有观察到硬件行为，要准确报告验证层级：源码已检查、编译通过、烧录通过、串口日志已捕获，或物理运动已验证。

## 常见 MSPM0 电赛模块

把任务映射到 MSPM0 工作面：

- 电机 PWM：SysConfig 定时器/PWM + DriverLib 输出封装 + 输出限幅。
- 编码器：定时器/捕获/GPIO 中断 + 计数/速度计算 + 符号验证。
- 舵机：定时器 PWM + 校准脉宽范围 + 角度限幅。
- 超声：GPIO 触发 + 捕获/超时 + 中值滤波或有效性门限。
- IMU：I2C/SPI BSP + 偏置校准 + 滤波姿态估计。
- OLED/显示：I2C/SPI BSP + 简洁状态/参数显示。
- 按键：消抖输入 + 状态转换 + 急停。
- 串口调参：UART TX 日志 + 可选 RX 命令解析。

添加外部模块时，结合 `peripheral-driver` 使用。
