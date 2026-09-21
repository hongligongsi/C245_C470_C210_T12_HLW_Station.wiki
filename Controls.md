---
AIGC:
    Label: "1"
    ContentProducer: 001191440300708461136T1XGW3
    ProduceID: 0eef138c51ea465ff8c287090d93884d_ffb0aaf7b58411f1a816525400cd780f
    ReservedCode1: IqMaYP+3GOPvxRoyc8KWIWsBbKr89FwArXli1EbUiIV/HEq7MN286A1dy1kIezbj3LpIdScqx7qKTU/WrMZwOronXGwUqHjBN+9mod5hpPdwxh3a9twWS1CGv/geA9LcsNVcVol95w60XgoB3uG1VDfSO6H4BiQuwWvYWqNfPXF5813IJs6v4BMDBBE=
    ContentPropagator: 001191440300708461136T1XGW3
    PropagateID: 0eef138c51ea465ff8c287090d93884d_ffb0aaf7b58411f1a816525400cd780f
    ReservedCode2: IqMaYP+3GOPvxRoyc8KWIWsBbKr89FwArXli1EbUiIV/HEq7MN286A1dy1kIezbj3LpIdScqx7qKTU/WrMZwOronXGwUqHjBN+9mod5hpPdwxh3a9twWS1CGv/geA9LcsNVcVol95w60XgoB3uG1VDfSO6H4BiQuwWvYWqNfPXF5813IJs6v4BMDBBE=
---

# 操作指南

## 编码器版操作语义

| 场景 | 旋转编码器 | 短按 | 长按 |
| --- | --- | --- | --- |
| 主页 | 调温（按步进，自动开机 / 唤醒） | 循环 3 组快捷温度 | 进入菜单 |
| 菜单 | 上下滚动 / 编辑时改值 | 进入 / 编辑 / 确认 / 开关 | 返回上级 / 退出 |
| 校准页 | 增减校准值 | 保存并退出 | 放弃并退出 |
| 休眠中 | — | — | 解除休眠 |
| 故障页 | — | 清除故障 | — |

## 按键版（`hc32f460jeta-btn`）操作语义

按键版与编码器版操作语义一一对应：

| 按键 | 单击 | 长按 |
| --- | --- | --- |
| 加 / 减 | 调节一步 | 连发（350ms 后起步，100ms / 步） |
| 确认 | 选择 / 进入 / 确认 / 开关 | 返回上级 / 退出 / 解除休眠 |

按键版默认与编码器共用同座引脚（A = 加，B = 减，C = 确认）；接线不同时用宏覆盖：

```
-DBTN_UP_PIN= -DBTN_DOWN_PIN= -DBTN_OK_PIN=
```

## 状态机与优先级

优先级从高到低：

```
故障 → 无烙铁头/换芯 → 未开机 → 休眠 → 待机 → BOOST → 正常加热
```

| 状态 | 行为 | 进入条件 | 退出方式 |
| --- | --- | --- | --- |
| 待机 STANDBY | 保温在「待机温度」（默认 100 °C） | 支架休眠线触发，或待机时间到期 | 手柄操作唤醒（震动 / 旋钮 / 按键） |
| 休眠 SLEEP | 停止加热 | 待机状态持续「休眠时间」（默认 30min）未解除 | 仅长按编码器唤醒 |
| BOOST | 目标温度 +50 °C 强化加热 | 工具设置中开启后按 HOME 键触发 | 超时自动退出或再次短按 |

### 时间逻辑（叠加计时）

- **待机时间** = 震动开关最后一次操作到进入待机的时长；
- **休眠时间** = 进入待机后再计时多久进入休眠。

> C210 / C245 无震动开关时，把「待机时间」设为 0，仅用支架休眠线 + 休眠时间。

### 唤醒规则

| 动作 | 能否退出待机 | 能否退出休眠 |
| --- | --- | --- |
| 晃动手柄（震动 / 滚珠开关） | 可以 | 不可以 |
| 旋钮 / 按键操作 | 可以 | 不可以 |
| 长按编码器 | 可以 | 可以（唯一方式） |

## 使用流程示例

1. **上电** → 固件识别手柄型号，顶栏显示 C210 / T12 / C245 / C470；
2. **主页旋转** → 调温（此操作会自动开机 / 唤醒）；
3. **主页短按** → 在 3 组快捷温度之间循环，当前通道高亮；
4. **主页长按** → 进入菜单（树状中文逻辑菜单，英文标签）；
5. **放置手柄到支架** → 支架休眠线触发待机保温，超时后进入休眠停热；
6. **长按编码器** → 解除休眠恢复工作。

上一章：[屏幕与显示配置](Display)　|　下一章：[菜单与设置](Menu)
*（内容由AI生成，仅供参考）*
