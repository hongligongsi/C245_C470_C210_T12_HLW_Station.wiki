---
AIGC:
    Label: "1"
    ContentProducer: 001191440300708461136T1XGW3
    ProduceID: 0eef138c51ea465ff8c287090d93884d_05056076b58511f183e7525400de85a5
    ReservedCode1: Yrc5rskopUmX+SgpM4tkD/ByYlS6FBuUokXd7TwBrGi989GNHdqTfc0tblcqRehk3rMRN0AUVhI8VNaf+JD2n51g2PCn4giU5yvvt7y+wVHH/oGPPBAVbhVboCAKysYE6bX7cD6V9kca5zSgZirIJl5dHicJWwtO77OFCq/vyZviSrcNJQIy5CfNvys=
    ContentPropagator: 001191440300708461136T1XGW3
    PropagateID: 0eef138c51ea465ff8c287090d93884d_05056076b58511f183e7525400de85a5
    ReservedCode2: Yrc5rskopUmX+SgpM4tkD/ByYlS6FBuUokXd7TwBrGi989GNHdqTfc0tblcqRehk3rMRN0AUVhI8VNaf+JD2n51g2PCn4giU5yvvt7y+wVHH/oGPPBAVbhVboCAKysYE6bX7cD6V9kca5zSgZirIJl5dHicJWwtO77OFCq/vyZviSrcNJQIy5CfNvys=
---

# 校准

进入「校准」菜单，选择任一项即进入**全屏实时校准页**（显示 V / I / P / T 实时值 + 曲线）。

## 三项校准

| 项目 | 校准方法 | 范围 / 备注 |
| --- | --- | --- |
| **VBUS K** | 万用表测实际供电电压，旋转旋钮使屏幕 Voltage 与万用表一致 | 电压系数 |
| **CJC** | 冷态下根据实测室温修正冷结偏移 | -30 ~ +30 °C |
| **T CAL** | 以 350 °C 为校准点，配合外置测温设备修正温度增益 | 80 ~ 120%，100% = 不修正 |

## 操作方式

| 操作 | 效果 |
| --- | --- |
| 旋转编码器 | 增减校准值 |
| 短按 | 保存并退出（写入 Flash，改动立即生效） |
| 长按 | 放弃并退出 |

## 何时需要校准

| 现象 | 建议校准项 |
| --- | --- |
| 屏幕电压读数与万用表不一致 | VBUS K |
| 冷态（室温）显示温度存在固定偏差 | CJC |
| 350 °C 实际温度与显示偏差成比例 | T CAL（需外部测温设备） |

> 没有外部测温设备时保持默认即可，不要凭感觉随意修改 T CAL。

## 与「系统重置」的关系

菜单「重置配置」会保留主题与校准，只重置其余参数；「系统重置」为全部出厂，校准值也会被清除。

上一章：[PID 与控温调参](PID)　|　下一章：[保护与故障](Protection)
*（内容由AI生成，仅供参考）*
