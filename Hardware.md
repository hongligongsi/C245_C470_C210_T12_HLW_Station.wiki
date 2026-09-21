---
AIGC:
    Label: "1"
    ContentProducer: 001191440300708461136T1XGW3
    ProduceID: 0eef138c51ea465ff8c287090d93884d_fc64d17db58411f1a816525400cd780f
    ReservedCode1: GJhcp6KZ4Ln6Kjn9cECZYvdZ7k5ry5vg10yXLC8/MBY1eqPsUCDgrM3vsrzGgoxvbVPq9wU2mO4Iv7D6CDXvyBK1fCytgZ1Y+p380Pmgab0G2cYXwEZCL3pyiS7MmAAiq4JTwJSQoc4fTHKV5xdEN8RCzr+N2FUDFj7T5MMTDX/Trv34xPO+8ehrVfA=
    ContentPropagator: 001191440300708461136T1XGW3
    PropagateID: 0eef138c51ea465ff8c287090d93884d_fc64d17db58411f1a816525400cd780f
    ReservedCode2: GJhcp6KZ4Ln6Kjn9cECZYvdZ7k5ry5vg10yXLC8/MBY1eqPsUCDgrM3vsrzGgoxvbVPq9wU2mO4Iv7D6CDXvyBK1fCytgZ1Y+p380Pmgab0G2cYXwEZCL3pyiS7MmAAiq4JTwJSQoc4fTHKV5xdEN8RCzr+N2FUDFj7T5MMTDX/Trv34xPO+8ehrVfA=
---

# 硬件与接线

- 主控：**HC32F460JETA LQFP48**（Cortex-M4F，512KB Flash / 192KB SRAM）
- 依据原理图：`SCH_T12_HLW470-245-210_V1.7-高压版`

## 引脚分配

| 功能 | 引脚 | 说明 |
| --- | --- | --- |
| EC11 编码器 A / B / 按键 | PA1 / PA0 / PA2 | 低有效，RC 滤波 |
| HLW 换芯开关 | PA3 (HLW_SW) | 低有效，300ms 消抖停热 |
| HLW 休眠线 | PA4 (HLW_SLE) | 低有效 |
| 手柄 ID 识别 | PA5 (GET_ID) | 板内上拉三档：接地 = C210 / 经 10K = T12 / 悬空 = C245 |
| 加热电流采样 | PA6 | 5mΩ + 增益 20 运放 |
| 烙铁头温度 | PA7 (T12-AD) | 热电偶运放增益 ≈ 212.77 |
| 输入电压采样 | PB0 | 47k / 可调下电阻分压 |
| T12 支架休眠 | PA8 (SLEEP) | 低有效 |
| 加热 PWM | PA9 | TIMA1 硬件 PWM，1kHz |
| 屏幕 CS / CLK / SDA / DC / RST | PA14 / PA15 / PB4 / PB5 / PB6 | 软件 SPI |
| 背光 | PB9 | 软件 PWM，100Hz |
| 蜂鸣器 | PB8 | 2.7kHz 无源 |
| 震动 / 滚珠开关 | `PIN_VIBRATION`（编译期可选） | V1.7 板默认未引出 |

## 手柄接口针脚定义

| 针脚 | 功能 | 线色（C210 / C245） | 线色（T12） |
| --- | --- | --- | --- |
| 1 | 震动开关（仅 T12 有） | — | 蓝 |
| 2 | 热电偶温度 ADC | 黄 | 黄 |
| 3 | 型号 ID | 绿 | 绿 |
| 4 | 电源负极（GND） | 红 | 红 |
| 5 | 电源正极（24V） | — | — |

## 手柄型号识别

三种手柄的 ID 档位由**手柄内部接线**决定，无需外部跳线：

| 手柄 | ID 线接法 | 板上 GET_ID 读数（12bit） |
| --- | --- | --- |
| **HLW C210** | ID 直接接地 | ≈ 0 |
| **T12** | ID 经 10K 电阻接地 | 居中（上拉 10K 时 ≈ 2048） |
| **HLW C245** | ID 悬空 | ≈ 满量程（4095） |

默认判定阈值：

| 判定结果 | 条件 |
| --- | --- |
| C210 | raw < 400 |
| T12 | raw < 3000（且 ≥ 400） |
| C245 | raw ≥ 3000 |

若与实际手柄不符：实测三个手柄插上后的 GET_ID 原始读数，用宏覆盖阈值：

```
-DTIPID_TH_C210=实测值 -DTIPID_TH_C245=实测值
```

> C210 / C245 接头内部无震动开关，靠支架休眠线（PA8）或休眠时间进入休眠；T12 手柄的滚珠开关接针脚 1，配合 `PIN_VIBRATION` 编译宏使用。

## 双压输入与交叉校验

高压版主机支持 24V / 48V 双压输入，固件按「手柄型号 × 输入电压」交叉校验，组合不匹配立即报错停热：

| 手柄（ID 档） | 输入电压 | 状态 |
| --- | --- | --- |
| C245（悬空 ID） | 18 ~ 34V | **245 状态**（24V 满功率基准） |
| C245（悬空 ID） | 40 ~ 52V | **470 状态**（48V 满功率基准，顶栏显示 C470） |
| T12 / C210 | 18 ~ 34V | 正常 24V 工作 |
| 任意组合 | 34 ~ 40V 之间 / >52V / <18V | **V/TIP ERR 故障**，停止加热 |

要点：

- 匹配校验在**上电 1s 后**启动（避开 ID 消抖期），运行中持续监测；电压恢复匹配 1s 后故障自动清除。
- 保护意义：防止 48V 电源误插到 24V 发热芯（T12 / C210 / C245）造成立即烧毁；36V 等两窗口之间的电压视为异常输入。
- 470 状态下电压前馈标称自动切换为 48V，同一组 PID 参数在两种状态下控温增益一致。
- 窗口阈值可用编译宏覆盖：`-DVTIP_LO_24=` / `-DVTIP_HI_24=` / `-DVTIP_LO_48=` / `-DVTIP_HI_48=`（单位 V）。

## 震动 / 滚珠开关

手柄带滚珠 / 震动开关时：

1. 在 `build_flags` 增加 `-DPIN_VIBRATION=PAx`；
2. 工具设置中把「待机时间」设为非 0、「VIB SW」置 ON；
3. 晃动手柄即阻止 / 退出待机（**休眠仍需长按解除**）。

下一章：[屏幕与显示配置](Display)
*（内容由AI生成，仅供参考）*
