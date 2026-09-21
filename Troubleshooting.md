---
AIGC:
    Label: "1"
    ContentProducer: 001191440300708461136T1XGW3
    ProduceID: 0eef138c51ea465ff8c287090d93884d_08388060b58511f1a816525400cd780f
    ReservedCode1: lV+o0zQcIg0ZfBw8mCzCxULyTIcIfwlTTl61twQ60v+NXw7M5I0TsvM574tNF8bvNz1bGqvLsX4OF6/fYY/duKaBhV9iD00WbsNW40DsuxgEoVPl8itdAFQyNKZw8kWcAz2BHHQkw2HVFsLvtxfeVlNVhyUBEg37ITgIlmSRypcePVwaChNSHt12cfw=
    ContentPropagator: 001191440300708461136T1XGW3
    PropagateID: 0eef138c51ea465ff8c287090d93884d_08388060b58511f1a816525400cd780f
    ReservedCode2: lV+o0zQcIg0ZfBw8mCzCxULyTIcIfwlTTl61twQ60v+NXw7M5I0TsvM574tNF8bvNz1bGqvLsX4OF6/fYY/duKaBhV9iD00WbsNW40DsuxgEoVPl8itdAFQyNKZw8kWcAz2BHHQkw2HVFsLvtxfeVlNVhyUBEg37ITgIlmSRypcePVwaChNSHt12cfw=
---

# 故障排查

> 排查原则：先看屏幕上的故障提示（`V/TIP ERR`、`SENSOR ERROR`、无烙铁头），再核对硬件接线与编译宏配置。

## 屏幕类

### 屏幕不亮 / 花屏

1. 确认 `LCD_TYPE` 与实际屏幕型号、分辨率匹配（见 [屏幕与显示配置](Display)）；
2. 检查软件 SPI 接线：CS / CLK / SDA / DC / RST = PA14 / PA15 / PB4 / PB5 / PB6；
3. 背光由 PB9 软件 PWM 驱动，检查「基本设置 → 亮度」是否被调到极低。

### 屏幕能显示但方向颠倒 / 镜像

加宏覆盖：`-DLCD_MADCTL=0xA0`（备选 `0xE0` / `0x20`）。

### 画面存在偏移 / 边缘截断

按屏幕批次用 `-DLCD_X_OFFSET=` / `-DLCD_Y_OFFSET=` 微调。

## 手柄识别类

### 顶栏型号与实际手柄不符

1. 核对 ID 线接法：接地 = C210 / 经 10K 接地 = T12 / 悬空 = C245；
2. 实测三个手柄插上后的 GET_ID 原始读数，用宏覆盖默认阈值：
   `-DTIPID_TH_C210=实测值 -DTIPID_TH_C245=实测值`；
3. 默认阈值为 raw < 400 → C210；< 3000 → T12；≥ 3000 → C245。

## 加热与故障提示类

### 显示 V/TIP ERR 且不加热

1. 测量实际供电电压，确认落在对应窗口内：24V 手柄（T12 / C210 / C245）需 18 ~ 34V；C245 在 40 ~ 52V 进入 470 状态；
2. 34 ~ 40V、>52V、<18V 均判为异常输入，换成合格电源即可；
3. 电压恢复到匹配窗口后约 1s，故障自动清除，无需手动处理。

### 显示 SENSOR ERROR 且锁定不加热

判据为「占空比 >50% 持续 8 秒，温升不足 5 °C」，可能原因：

- 热电偶短路到地；
- 运放损坏；
- 加热 MOS 失效。

检查烙铁头热电偶与采样通道后，在故障页**短按编码器手动清除**该锁定。

### 温度始终偏低 / 偏高

1. 冷态偏差 → 校准 **CJC**（冷结偏移，-30 ~ +30 °C）；
2. 350 °C 附近成比例偏差 → 配合外部测温设备校准 **T CAL**（80 ~ 120%）；
3. 无外部测温设备时保持默认，不要随意修改。

### 屏幕电压与万用表不一致

进入「校准 → VBUS K」，旋转旋钮使屏幕 Voltage 与万用表读数一致，短按保存。

### 回温慢 / 温度过冲

- 回温慢：适当提高 P、I，或加大控制带；
- 过冲：适当降低 P、I、D，或降低控制带；
- 保守可试 **20 / 0.1 / 18**；
- 注意不同烙铁头的内阻与热电偶差异会导致同参数表现不同。

更多见 [PID 与控温调参](PID)。

### 换电源后加热功率变化明显

固件已内置电压前馈（占空比按 `(24V/Vbus)²` 补偿，系数上限 4×），正常情况下 19V 与 24 / 32V 电源功率观感一致。若仍不一致，检查实际母线电压是否在保护窗口内。

### 识别为 C210 时功率上不去

属正常设计：C210 输出自动钳位 60%，防止细发热芯过载。

## 休眠 / 唤醒类

### 手柄放着不动就停热

支架休眠线（PA8）触发待机保温；待机持续「休眠时间」（默认 30min）后进入休眠停热。长按编码器解除休眠。

### 摇晃手柄没反应

1. 确认手柄带滚珠 / 震动开关（C210 / C245 接头内部**无**震动开关，T12 才有）；
2. 确认 `build_flags` 已加 `-DPIN_VIBRATION=PAx`（V1.7 板默认未引出该引脚）；
3. 工具设置中把「待机时间」设为非 0，并将「VIB SW」置 ON；
4. 注意震动只能阻止 / 退出待机，**休眠仍需长按解除**。

## 烧录与配置类

### 烧录失败

使用 pyOCD + CMSIS-DAP（under-reset 连接）：

```bash
pyocd load --target hc32f460xe -O connect_mode=under-reset \
  .pio/build/hc32f460jeta/firmware.bin
```

确认调试器已连接、目标已进入 under-reset 模式；按键版注意换成对应环境目录。

### 升级固件后参数被重置

设置结构带版本号，版本变化或 Flash 中无有效配置时会自动恢复一次出厂默认值并重新写入，属正常现象，重新设置即可。

上一章：[保护与故障](Protection)　|　下一章：[源码结构与开发](Development)
*（内容由AI生成，仅供参考）*
