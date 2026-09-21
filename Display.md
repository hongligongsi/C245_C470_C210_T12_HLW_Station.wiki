---
AIGC:
    Label: "1"
    ContentProducer: 001191440300708461136T1XGW3
    ProduceID: 0eef138c51ea465ff8c287090d93884d_fe0cb588b58411f183e7525400de85a5
    ReservedCode1: jkUSUgp+HpmjhNNpS6dSOl0DESFm/vHqOpnB23dSNW8lW7yuw+8Kt4fytPziRwYSC7VlZTNFokb9DqEkCR0XB2Qdbx1mRjQc625rp+OCRzIwA+rtXF8RuOcV+mReGBTdjVygdvRlK/w8s04vVJbX8j/PcClDq3OHvl+UMKQ6QbdjuU7J4xqJmtt1fk8=
    ContentPropagator: 001191440300708461136T1XGW3
    PropagateID: 0eef138c51ea465ff8c287090d93884d_fe0cb588b58411f183e7525400de85a5
    ReservedCode2: jkUSUgp+HpmjhNNpS6dSOl0DESFm/vHqOpnB23dSNW8lW7yuw+8Kt4fytPziRwYSC7VlZTNFokb9DqEkCR0XB2Qdbx1mRjQc625rp+OCRzIwA+rtXF8RuOcV+mReGBTdjVygdvRlK/w8s04vVJbX8j/PcClDq3OHvl+UMKQ6QbdjuU7J4xqJmtt1fk8=
---

# 屏幕与显示配置

## 选择屏幕型号

在 `platformio.ini` 的 `build_flags` 中修改 `LCD_TYPE`：

| 值 | 分辨率 | 控制器 | 方向 |
| --- | --- | --- | --- |
| 0（需自行切回） | 80×160 | ST7735 | 竖屏 |
| 1 | 135×240 | ST7789 | 竖屏 |
| 2 | 240×240 | ST7789 | 方屏 |
| **3（默认）** | **320×240** | **ST7789V2** | **横屏** |

驱动层位于 `src/tft.h` / `src/tft.cpp`（ST7735 / ST7789 软件 SPI + 帧缓冲）。

## 显示异常处理

### 画面方向颠倒 / 镜像

加编译宏覆盖 `LCD_MADCTL`：

```
-DLCD_MADCTL=0xA0
```

备选值：`0xE0` / `0x20`。

### 画面存在偏移

屏幕批次若存在偏移，用宏调整：

```
-DLCD_X_OFFSET=<值> -DLCD_Y_OFFSET=<值>
```

## 内存占用参考

| 构建 | Flash | RAM |
| --- | --- | --- |
| 320×240 横屏 | ≈ 44KB（8.4%） | ≈ 167KB（85.2%，主要为显示帧缓冲） |
| 小屏 80×160 | ≈ 43KB | ≈ 39KB（20%） |

> 大分辨率构建的 RAM 主要被显示帧缓冲占用，这是选屏时需要注意的主要约束。

## UI 主题

菜单「主题风格」提供 **标准 / 曲线** 两种风格 × **深色 / 浅色** 主题组合。主页支持标准 / 曲线 / 宽屏三种布局形态（见 `src/ui.h` / `src/ui.cpp`）。曲线页为温度（蓝线）+ 功率（绿线）双波形，左轴 0–480 °C、右轴 0–100%，带刻度网格。

上一章：[硬件与接线](Hardware)　|　下一章：[操作指南](Controls)
*（内容由AI生成，仅供参考）*
