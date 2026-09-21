---
AIGC:
    Label: "1"
    ContentProducer: 001191440300708461136T1XGW3
    ProduceID: 0eef138c51ea465ff8c287090d93884d_015bb02eb58511f1a816525400cd780f
    ReservedCode1: fN52pdwgrrQIO0jtw75QT8jtqXGCb9+9U0gDPs3eiaxemoaYDSz4Vux4Y0lAh0rtODjt8MSvfSzYlnMS7hfDuNvQ/RZZ+FU9TxQKEX5sSXDoJF/TXsynsx+OvK3K5LCtcGns9YNiEVf/3FQDauyUby4YLqqprCM4IfMkb60eMOq7SjrMtqr+8sddhHA=
    ContentPropagator: 001191440300708461136T1XGW3
    PropagateID: 0eef138c51ea465ff8c287090d93884d_015bb02eb58511f1a816525400cd780f
    ReservedCode2: fN52pdwgrrQIO0jtw75QT8jtqXGCb9+9U0gDPs3eiaxemoaYDSz4Vux4Y0lAh0rtODjt8MSvfSzYlnMS7hfDuNvQ/RZZ+FU9TxQKEX5sSXDoJF/TXsynsx+OvK3K5LCtcGns9YNiEVf/3FQDauyUby4YLqqprCM4IfMkb60eMOq7SjrMtqr+8sddhHA=
---

# 菜单与设置

主页长按编码器进入树状菜单（中文逻辑菜单，英文标签以适配 5×7 ASCII 字库）；旋钮滚动、短按选择 / 编辑、长按返回。

## 一级菜单

### 1. 基本设置

| 项目 | 说明 |
| --- | --- |
| 声音 | 蜂鸣器开关 |
| 亮度 | 背光 1 ~ 100%（软件 PWM） |
| 最低温 | 可设定的温度下限 |
| 最高温 | 可设定的温度上限 |
| 温度步进 | 主页调温步进，默认 5 °C |

### 2. 工具设置

| 项目 | 默认值 | 说明 |
| --- | --- | --- |
| 待机温度 | 100 °C | 待机保温目标 |
| 待机时间 | — | 0 表示不按时间进入待机（C210 / C245 无震动开关时建议设 0） |
| 休眠时间 | 30min | 进入待机后再计时多久进入休眠 |
| 快捷温度 ×3 | — | 主页短按循环的三组温度 |
| BOOST | — | 开启后可按 HOME 键触发 +50 °C 强化加热 |
| P | 25 | 比例系数 |
| I | 0.3 | 积分系数 |
| D | 15 | 微分系数 |
| 控制带 | 25 °C | 温差超过此值全速加热（积分分离） |
| 功率上限 | 70% | 输出占空比上限，100% 为不限功率 |
| 滚珠开关 | — | VIB SW：震动 / 滚珠开关使能 |

PID 各项含义与调参建议见 [PID 与控温调参](PID)。

### 3. 主题风格

标准 / 曲线 两种风格 × 深色 / 浅色 主题。

### 4. 校准

| 项目 | 作用 |
| --- | --- |
| VBUS K | 电压系数（与万用表对齐） |
| CJC | 冷结偏移（-30 ~ +30 °C） |
| T CAL | 350 °C 单点温度增益（80 ~ 120%，100% = 不修正） |

进入任一项即为全屏校准页，短按保存并写入 Flash，改动立即生效。详见 [校准](Calibration)。

### 5. 系统重置

| 选项 | 影响范围 |
| --- | --- |
| 重置配置 | 保留主题与校准，其余参数恢复默认 |
| 系统重置 | 全部出厂 |

### 6. 关于本机

显示固件与设备信息。

## 设置的持久化

所有设置存于**片内 Flash 末扇区**（模拟 EEPROM），写入时带 **CRC 校验 + 字段钳位**；设置结构带版本号，版本变化或 Flash 中无有效配置时自动恢复一次出厂默认值并重新写入。

> 因此从旧版本固件升级后看到参数被重置，属正常现象，重新设置即可。

上一章：[操作指南](Controls)　|　下一章：[PID 与控温调参](PID)
*（内容由AI生成，仅供参考）*
