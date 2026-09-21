---
AIGC:
    Label: "1"
    ContentProducer: 001191440300708461136T1XGW3
    ProduceID: 0eef138c51ea465ff8c287090d93884d_0691bf74b58511f1a816525400cd780f
    ReservedCode1: OtmjK6zA5yd6MgMJbTapwkRPd6LhZVjDOpsQSXPO+NBRr3KvwIqNfpgPhPREklYTsc+pQqycFXstBnpob9gf/veOJDfu6xnP7TCcqYzgGeip7ZwmZmA7hNAp4yzWtsiIEEHsQ0RYePIRnp3vp6eLGqMDpSRSE8PAxYOIxPIeSVkrdcrEDTG7y0jyipk=
    ContentPropagator: 001191440300708461136T1XGW3
    PropagateID: 0eef138c51ea465ff8c287090d93884d_0691bf74b58511f1a816525400cd780f
    ReservedCode2: OtmjK6zA5yd6MgMJbTapwkRPd6LhZVjDOpsQSXPO+NBRr3KvwIqNfpgPhPREklYTsc+pQqycFXstBnpob9gf/veOJDfu6xnP7TCcqYzgGeip7ZwmZmA7hNAp4yzWtsiIEEHsQ0RYePIRnp3vp6eLGqMDpSRSE8PAxYOIxPIeSVkrdcrEDTG7y0jyipk=
---

# 保护与故障

## 保护阈值一览

| 保护项 | 阈值 | 说明 |
| --- | --- | --- |
| 欠压 | 17V | 低于阈值停止加热 |
| 过压 | 50.5V | 高于阈值停止加热 |
| 超温 | 480 °C | 实测温度上限保护 |
| 过流 | 6A | 加热电流上限保护 |
| 无烙铁头检测 | — | 未检测到烙铁头时不加热 |
| 传感器看门狗 | 8s 内锁停 | 大功率输出无温升判定 |

## V/TIP ERR（型号 × 电压不匹配）

固件按「手柄型号 × 输入电压」交叉校验，组合不匹配立即报错停热：

| 手柄（ID 档） | 输入电压 | 状态 |
| --- | --- | --- |
| C245（悬空 ID） | 18 ~ 34V | **245 状态**（24V 满功率基准） |
| C245（悬空 ID） | 40 ~ 52V | **470 状态**（48V 满功率基准，顶栏显示 C470） |
| T12 / C210 | 18 ~ 34V | 正常 24V 工作 |
| 任意组合 | 34 ~ 40V 之间 / >52V / <18V | **V/TIP ERR 故障**，停止加热 |

- 匹配校验在上电 **1s 后**启动（避开 ID 消抖期），运行中持续监测；
- 电压恢复匹配 **1s 后**故障自动清除；
- 保护意义：防止 48V 电源误插到 24V 发热芯（T12 / C210 / C245）造成立即烧毁；36V 等两窗口之间的电压视为异常输入；
- 窗口阈值可用编译宏覆盖：`-DVTIP_LO_24=` / `-DVTIP_HI_24=` / `-DVTIP_LO_48=` / `-DVTIP_HI_48=`（单位 V）。

## SENSOR ERROR（无温升看门狗）

**判据**：占空比 >50% 持续 **8 秒**而温升不足 **5 °C** → 锁定 `SENSOR ERROR`，需**手动清除**。

**可能原因**：

- 热电偶短路到地；
- 运放损坏；
- 加热 MOS 失效。

## 其他保护行为

| 机制 | 行为 |
| --- | --- |
| 软刹车 | 实测温度超过目标 5 °C 立即关断并清积分（早于 480 °C 保护） |
| C210 输出钳位 | 识别为 C210 时输出自动钳位 **60%**，防细发热芯过载 |
| 换芯开关 | HLW_SW（PA3）低有效，**300ms 消抖**后停热 |
| 支架休眠 | T12 支架休眠线（PA8）低有效，触发进入待机保温 |
| 设置存储 | Flash 写入带 CRC 校验 + 字段钳位，损坏时回落到默认值 |

## 故障页操作

| 操作 | 效果 |
| --- | --- |
| 短按编码器 | 清除故障 |

上一章：[校准](Calibration)　|　下一章：[故障排查](Troubleshooting)
*（内容由AI生成，仅供参考）*
