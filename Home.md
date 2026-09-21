---
AIGC:
    Label: "1"
    ContentProducer: 001191440300708461136T1XGW3
    ProduceID: 0eef138c51ea465ff8c287090d93884d_f64d5c2cb58411f183e7525400de85a5
    ReservedCode1: 467I8ngZZU/OgUeyaRKWN6t2ryUTUau2bmclZ1isbmmn2IWXbKgUH8ZFUIUHThfaJH2nGlJGtIs0LHFMK1wc4Al0xTaFeOZUdMyRVdNgk6MZJmPCDlbAMnbR+rrkmtyUQWEXpYmbwaobAPjlPKFth9Zl3Hk2Qw32uQxr9uhcXH6McdDF2Qh9jHMu1V8=
    ContentPropagator: 001191440300708461136T1XGW3
    PropagateID: 0eef138c51ea465ff8c287090d93884d_f64d5c2cb58411f183e7525400de85a5
    ReservedCode2: 467I8ngZZU/OgUeyaRKWN6t2ryUTUau2bmclZ1isbmmn2IWXbKgUH8ZFUIUHThfaJH2nGlJGtIs0LHFMK1wc4Al0xTaFeOZUdMyRVdNgk6MZJmPCDlbAMnbR+rrkmtyUQWEXpYmbwaobAPjlPKFth9Zl3Hk2Qw32uQxr9uhcXH6McdDF2Qh9jHMu1V8=
---

# T12 / HLW C245 / C210 智能焊台固件

基于 **HC32F460JETA**（Cortex-M4F，512KB Flash / 192KB SRAM）的通用 T12 / HLW C245 / C210（兼容 C470 手柄座）焊台固件，使用 **PlatformIO + Arduino 框架**开发。

主控：**HC32F460JETA LQFP48**，硬件依据 `SCH_T12_HLW470-245-210_V1.7-高压版` 原理图。

> 本文档是 [项目仓库](https://github.com/hongligongsi/C245_C470_C210_T12_HLW_Station) 的 Wiki 首页，右侧（或底部）侧栏可跳转各分页。

---

## 特性概览

| 分类 | 能力 |
| --- | --- |
| 多手柄支持 | T12 / HLW C245 / HLW C210 / HLW C470，通过手柄座 `GET_ID` 电阻自动识别型号（C210 支持 24V 供电） |
| 双压自适应 | 24V 输入 → 245 状态；48V 输入 → 470 状态（C470 大功率芯）。电压前馈标称随状态自动切换，顶栏型号跟随显示 C245 / C470 |
| 彩屏 UI | 0.96" 80×160（ST7735）、1.14" 135×240、1.3/1.54" 240×240、2.0~3.2" 320×240 横屏（ST7789V2，软件 SPI） |
| 实时曲线 | 温度（蓝线）+ 功率（绿线）双波形，左轴 0–480 °C / 右轴 0–100% 刻度网格，直观判断回温与过冲 |
| 全程 PID 控温 | 积分分离、微分先行、条件积分抗饱和、超温软刹车、供电电压前馈；P / I / D / 控制带 / 功率上限全部菜单可调 |
| 实时遥测 | 输入电压 V、加热电流 A、实时功率 W（U×I） |
| 快捷温度 | 3 组快捷温度，主页短按一键循环，当前通道高亮 |
| 自动状态机 | 正常加热 / BOOST 一键升温 / 待机保温 / 支架休眠 / 时间休眠停热，支持手柄震动（滚珠）开关唤醒 |
| 可视化校准 | 全屏实时校准页（V / I / P / T + 曲线），支持电压系数、冷结偏移（CJC）、350 °C 单点温度增益（T CAL） |
| 保护功能 | 欠压 17V / 过压 50.5V / 超温 480 °C / 过流 6A / 无烙铁头检测 / 大功率无温升传感器看门狗；识别为 C210 时输出自动钳位 60% 防细发热芯过载 |
| 持久化 | 所有设置存片内 Flash 末扇区（模拟 EEPROM），CRC 校验 + 字段钳位 |
| 菜单 | 树状中文逻辑菜单（英文标签适配 5×7 ASCII 字库）：旋钮滚动 / 短按选择编辑 / 长按返回 |
| 其他 | 软件 PWM 背光 1–100% 可调、蜂鸣器开关 |

---

## Wiki 导航

| 页面 | 内容 |
| --- | --- |
| [快速开始](Quick-Start) | 环境准备、克隆、编译、烧录（pyOCD + CMSIS-DAP） |
| [硬件与接线](Hardware) | 主控引脚表、手柄接口针脚、ID 识别、双压交叉校验 |
| [屏幕与显示配置](Display) | `LCD_TYPE` 选型表、方向与偏移宏、内存占用 |
| [操作指南](Controls) | 编码器 / 按键语义、状态机与优先级、待机与休眠逻辑 |
| [菜单与设置](Menu) | 一级菜单六项明细、默认值、两种重置的区别 |
| [PID 与控温调参](PID) | 参数含义、调参经验值、控制算法与电压前馈 |
| [校准](Calibration) | VBUS K / CJC / T CAL 三项标定流程 |
| [保护与故障](Protection) | 各类阈值、V/TIP ERR、SENSOR ERROR、无烙铁头检测 |
| [故障排查](Troubleshooting) | 常见现象 → 原因 → 处理办法 |
| [源码结构与开发](Development) | 目录结构、文件职责、编译宏速查、资源占用 |

---

## 快速上手（30 秒版）

```bash
# 1. 安装 PlatformIO（VS Code 插件或 CLI）
# 2. 克隆工程
git clone https://github.com/hongligongsi/C245_C470_C210_T12_HLW_Station.git
cd C245_C470_C210_T12_HLW_Station

# 3. 编译（默认 EC11 编码器 + 320×240 横屏）
pio run

# 4. 烧录（pyOCD + CMSIS-DAP，under-reset 连接）
pyocd load --target hc32f460xe -O connect_mode=under-reset \
  .pio/build/hc32f460jeta/firmware.bin
```

首次烧录说明：设置结构带版本号，从旧版本固件升级（或 Flash 中无有效配置）时会自动恢复一次出厂默认值并重新写入，属正常现象。

---

## 三种手柄一览

| 手柄 | ID 线接法 | 板上 GET_ID 读数（12bit） |
| --- | --- | --- |
| **HLW C210** | ID 直接接地 | ≈ 0 |
| **T12** | ID 经 10K 电阻接地 | 居中（上拉 10K 时 ≈ 2048） |
| **HLW C245** | ID 悬空 | ≈ 满量程（4095） |

> C210 / C245 接头内部无震动开关，靠支架休眠线（PA8）或休眠时间进入休眠；T12 手柄的滚珠开关接针脚 1，配合 `PIN_VIBRATION` 编译宏使用。

---

## 许可证

[MIT License](https://github.com/hongligongsi/C245_C470_C210_T12_HLW_Station/blob/main/LICENSE) © srh
*（内容由AI生成，仅供参考）*
