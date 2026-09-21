---
AIGC:
    Label: "1"
    ContentProducer: 001191440300708461136T1XGW3
    ProduceID: 0eef138c51ea465ff8c287090d93884d_face1a85b58411f1a816525400cd780f
    ReservedCode1: kbbGXQxpwpJx4dUh1XD0m2zDJ8+9AR4SvaaM0PGOa4Z+jR8bf4ozufEoSXaSAt8BvpHjl9hbbiIWf0RTPq0juMfh0m9WsRWBAmBurh3ob4yRqbxSv5NE6yVaGz4CbJmiVnFhpCvIR8A1f8exxoWfiErHD+Ih1Rk493Qd/8CXrkZru+7hAJ07Gt3/q0U=
    ContentPropagator: 001191440300708461136T1XGW3
    PropagateID: 0eef138c51ea465ff8c287090d93884d_face1a85b58411f1a816525400cd780f
    ReservedCode2: kbbGXQxpwpJx4dUh1XD0m2zDJ8+9AR4SvaaM0PGOa4Z+jR8bf4ozufEoSXaSAt8BvpHjl9hbbiIWf0RTPq0juMfh0m9WsRWBAmBurh3ob4yRqbxSv5NE6yVaGz4CbJmiVnFhpCvIR8A1f8exxoWfiErHD+Ih1Rk493Qd/8CXrkZru+7hAJ07Gt3/q0U=
---

# 快速开始

## 1. 安装开发环境

安装 **PlatformIO**（任选其一）：

- VS Code 插件：扩展市场搜索 `PlatformIO IDE`
- 命令行：`pip install platformio`

平台与工具链在首次编译时自动安装（社区平台 `platform-hc32f46x`、`arm-none-eabi-gcc 12.3.1`），无需手动配置。

## 2. 克隆工程

```bash
git clone https://github.com/hongligongsi/C245_C470_C210_T12_HLW_Station.git
cd C245_C470_C210_T12_HLW_Station
```

## 3. 选择屏幕型号

在 `platformio.ini` 的 `build_flags` 中修改 `LCD_TYPE`（详见 [屏幕与显示配置](Display)）。

默认：`LCD_TYPE=3`，即 320×240 横屏 / ST7789V2。

## 4. 编译

```bash
# 默认环境：EC11 旋转编码器
pio run

# 三键版（加 / 减 / 确认）
pio run -e hc32f460jeta-btn
```

产物路径：

| 环境 | 输入设备 | 构建命令 | 产物目录 |
| --- | --- | --- | --- |
| `hc32f460jeta`（默认） | EC11 旋转编码器 | `pio run` | `.pio/build/hc32f460jeta/` |
| `hc32f460jeta-btn` | 三键：加 / 减 / 确认 | `pio run -e hc32f460jeta-btn` | `.pio/build/hc32f460jeta-btn/` |

> 两种固件的界面、菜单、行为完全一致，仅输入设备不同。

## 5. 烧录

本工程使用 **pyOCD + CMSIS-DAP** 调试器（under-reset 连接）：

```bash
pyocd load --target hc32f460xe -O connect_mode=under-reset \
  .pio/build/hc32f460jeta/firmware.bin
```

也可在 PlatformIO 中直接执行 **Upload**（使用 `platformio.ini` 中配置的同一命令）。按键版烧录时把 `firmware.bin` 路径换成 `.pio/build/hc32f460jeta-btn/firmware.bin`。

> **首次烧录提示**：设置结构带版本号，从旧版本固件升级（或 Flash 中无有效配置）时会自动恢复一次出厂默认值并重新写入，属正常现象。

## 6. 上电自检

1. 屏幕点亮，顶栏显示识别到的手柄型号（C210 / T12 / C245 / C470）；
2. 上电约 1 秒后开始「手柄型号 × 输入电压」匹配校验（避开 ID 消抖期）；
3. 若组合不匹配会显示 **V/TIP ERR** 并停止加热，检查电源电压与手柄型号（见 [保护与故障](Protection)）。

## 常用编译宏速查

| 目的 | 宏 | 说明 |
| --- | --- | --- |
| 屏幕型号 | `-DLCD_TYPE=n` | 0 / 1 / 2 / 3，见 [屏幕与显示配置](Display) |
| 屏幕方向修正 | `-DLCD_MADCTL=0xA0` | 画面颠倒 / 镜像时使用，备选 `0xE0` / `0x20` |
| 屏幕偏移 | `-DLCD_X_OFFSET=` / `-DLCD_Y_OFFSET=` | 屏幕批次存在偏移时调整 |
| 震动开关引脚 | `-DPIN_VIBRATION=PAx` | 手柄带滚珠 / 震动开关时启用 |
| 按键改引脚 | `-DBTN_UP_PIN=` / `-DBTN_DOWN_PIN=` / `-DBTN_OK_PIN=` | 按键版接线与默认不同时覆盖 |
| 手柄 ID 阈值 | `-DTIPID_TH_C210=` / `-DTIPID_TH_C245=` | 实测 GET_ID 原始读数后覆盖 |
| 电压窗口 | `-DVTIP_LO_24=` / `-DVTIP_HI_24=` / `-DVTIP_LO_48=` / `-DVTIP_HI_48=` | 单位 V |
| 电压前馈标称 | `-DNOMINAL_VBUS=xx` | 覆盖默认标称电压 |

下一章：[硬件与接线](Hardware)
*（内容由AI生成，仅供参考）*
