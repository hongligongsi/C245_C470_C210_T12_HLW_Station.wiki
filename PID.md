---
AIGC:
    Label: "1"
    ContentProducer: 001191440300708461136T1XGW3
    ProduceID: 0eef138c51ea465ff8c287090d93884d_030958f5b58511f1a816525400cd780f
    ReservedCode1: AtAlQ9ZifdJnYx1vJa7Q6EOoJuZcTK/HlRp29iG9mSi2qhxQyJIwJXIzH0YNw9XHKpJLHAiGlZPQ5cvifly3xM3b3MyAjZlnPWoq0xW4pRSB6IdoD11M7DiJi2EwLdPDZ4BY0RW+kKVuzbtZPshNwuvMxwuiEuSv2vYx8eVi9Ob9Emt608kyyjyK6BA=
    ContentPropagator: 001191440300708461136T1XGW3
    PropagateID: 0eef138c51ea465ff8c287090d93884d_030958f5b58511f1a816525400cd780f
    ReservedCode2: AtAlQ9ZifdJnYx1vJa7Q6EOoJuZcTK/HlRp29iG9mSi2qhxQyJIwJXIzH0YNw9XHKpJLHAiGlZPQ5cvifly3xM3b3MyAjZlnPWoq0xW4pRSB6IdoD11M7DiJi2EwLdPDZ4BY0RW+kKVuzbtZPshNwuvMxwuiEuSv2vYx8eVi9Ob9Emt608kyyjyK6BA=
---

# PID 与控温调参

## 默认参数

默认 **P = 25 / I = 0.3 / D = 15 / 控制带 = 25 °C / 功率上限 = 70%**，全部可在「工具设置」菜单中调整。

## 参数含义与调整后果

| 参数 | 作用 | 调整不当的后果 |
| --- | --- | --- |
| **P（比例）** | 温差比例系数，决定加热速度 | 过大引起温度振荡 |
| **I（积分）** | 温差积分系数，消除稳态误差、影响测温准确性 | 过大易过冲；不建议设 0 |
| **D（微分）** | 温差变化率预测，决定预判强度 | 过大过冲、过小回温缓慢 |
| **控制带** | 温差超过此值全速加热（积分分离），提高回温速度 | 取值不当易过冲 |
| **功率上限** | 输出占空比百分比上限，默认 70% | 100% 为不限功率，过高缩短烙铁头寿命 |

## 调参经验

- 默认值（**25 / 0.3 / 15**）回温快但偏激进；
- 保守可试 **20 / 0.1 / 18**，用回温速度换稳定性；
- 实测提高 P、I 都能加快回温，但更容易过冲；
- 注意各家烙铁头内阻与热电偶阻值不同，同样参数表现会有差异；
- 有外部测温设备时可进入校准菜单标定，无设备保持默认即可。

## 控制算法

控制周期 **50ms（20Hz）**，采样周期 **5ms**。

温度通道处理：每个采样 burst 内取 **8 次排序后最低 3 次平均**（只取加热关断相的干净数据），再经一阶 IIR 滤波。

控制策略：

| 机制 | 作用 |
| --- | --- |
| **积分分离** | \|误差\| > 控制带时全速加热、不累加积分，兼顾回温速度与小误差稳定性 |
| **微分先行**（derivative on measurement） | 微分项仅对实测温度求导，快捷切温 / 改设定值不会产生微分冲击 |
| **条件积分抗饱和**（clamping anti-windup） | PID 输出已饱和且误差仍推向饱和方向时暂停积分，抑制超调 |
| **软刹车** | 实测温度超过目标 5 °C 立即关断并清积分，早于 480 °C 硬件式保护 |
| **供电电压前馈** | 见下节 |
| **温度信号合理性检测** | 占空比 >50% 持续 8 秒而温升不足 5 °C 时锁定 `SENSOR ERROR`，需手动清除 |

## 供电电压前馈

加热丝功率 `P = D·U²/R`，最终占空比按 `(24V / Vbus)²` 补偿（系数上限 4×）。

- 同一组 PID 在 19V 笔记本电源与 24 / 32V 台机电源下的实际加热功率一致；
- 24V 时系数为 1，行为与无补偿完全相同；
- 标称电压可用 `-DNOMINAL_VBUS=xx` 覆盖；
- 手柄为 C245 且输入为 48V（470 状态）时，前馈标称自动切换为 48V，控温增益与 245 状态一致。

## 功率

实际功率按 `P = U·I = I²R = U²/R` 计算（R 为发热芯冷阻），屏幕 Power 一栏即 U×I 实时值。

上一章：[菜单与设置](Menu)　|　下一章：[校准](Calibration)
*（内容由AI生成，仅供参考）*
