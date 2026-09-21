---
AIGC:
    Label: "1"
    ContentProducer: 001191440300708461136T1XGW3
    ProduceID: 0eef138c51ea465ff8c287090d93884d_0a0269f7b58511f1a816525400cd780f
    ReservedCode1: 80YlbocKVHHVBU+j0qsJwsp97viq5oCF4nYKMIeLkIblHL16npvauyP/YJZsSoVCwqQA5gs4Nk8p3a4LxHNuVIsnWOwIr2oHmb0WF+2Ytm7Ol0ElvIjCRdlcDY3f2gklyeuSng7agTzJ1fvcY94OYl4bsL555YO5Xv5xvvlkefocZnB2t1slVq8luvo=
    ContentPropagator: 001191440300708461136T1XGW3
    PropagateID: 0eef138c51ea465ff8c287090d93884d_0a0269f7b58511f1a816525400cd780f
    ReservedCode2: 80YlbocKVHHVBU+j0qsJwsp97viq5oCF4nYKMIeLkIblHL16npvauyP/YJZsSoVCwqQA5gs4Nk8p3a4LxHNuVIsnWOwIr2oHmb0WF+2Ytm7Ol0ElvIjCRdlcDY3f2gklyeuSng7agTzJ1fvcY94OYl4bsL555YO5Xv5xvvlkefocZnB2t1slVq8luvo=
---

# 源码结构与开发

## 目录结构

```
C245_C470_C210_T12_HLW_Station/
├── platformio.ini          # PlatformIO 工程配置（屏幕型号在此切换）
├── boards/
│   └── hc32f460jeta.json   # 自定义板级定义（启用 OTS/EFM 驱动）
└── src/
    ├── main.cpp            # 主循环：事件分流、编码器、背光 PWM、蜂鸣
    ├── board.h             # 引脚 / 硬件参数 / 保护阈值 / ID 分档宏
    ├── station.h/.cpp      # ADC 采样、热电偶换算、PID、状态机、保护
    ├── settings.h/.cpp     # Flash 模拟 EEPROM 设置存储（CRC）
    ├── menu.h/.cpp         # 树状设置菜单（浏览/编辑/重置）
    ├── calib.h/.cpp        # 全屏可视化校准页
    ├── ui.h/.cpp           # 主页（标准/曲线/宽屏）、故障页、主题
    ├── tft.h/.cpp          # ST7735/ST7789 软件 SPI 驱动 + 帧缓冲
    ├── encoder.h/.cpp      # EC11 扫描（旋转/短按/长按/连发）
    ├── buzzer.h/.cpp       # 无源蜂鸣器
    └── font5x7.h           # 5×7 ASCII 点阵字库
```

## 各模块职责

| 文件 | 职责 |
| --- | --- |
| `main.cpp` | 主循环调度：事件分流、编码器/按键扫描、背光 PWM、蜂鸣器 |
| `board.h` | 集中定义引脚、硬件参数、保护阈值、手柄 ID 分档宏 |
| `station.cpp` | 采样（电压 / 电流 / 温度）、热电偶换算、PID 运算、状态机、保护逻辑 |
| `settings.cpp` | 设置项的 Flash 持久化（模拟 EEPROM / CRC / 字段钳位） |
| `menu.cpp` | 树状菜单的浏览、编辑、重置逻辑 |
| `calib.cpp` | 全屏校准页（VBUS K / CJC / T CAL） |
| `ui.cpp` | 主页三种布局、故障页、深色/浅色主题 |
| `tft.cpp` | 屏幕驱动与帧缓冲绘制 |
| `encoder.cpp` | EC11 旋转编码器扫描（旋转、短按、长按、连发） |
| `buzzer.cpp` | 无源蜂鸣器发声 |
| `font5x7.h` | ASCII 点阵字库（菜单英文标签） |

## 编译环境

| 环境 | 输入设备 | 构建 | 产物 |
| --- | --- | --- | --- |
| `hc32f460jeta`（默认） | EC11 旋转编码器 | `pio run` | `.pio/build/hc32f460jeta/` |
| `hc32f460jeta-btn` | 三键：加 / 减 / 确认 | `pio run -e hc32f460jeta-btn` | `.pio/build/hc32f460jeta-btn/` |

工具链：社区平台 `platform-hc32f46x` + `arm-none-eabi-gcc 12.3.1`（首次编译自动安装）。

## IntelliSense 配置

工程提供 `.clangd` 与 `compile_commands.json`：

```bash
pio run -t compiledb    # 重新生成 compile_commands.json
```

在 VS Code 中配合 **clangd** 或 **Microsoft C/C++** 扩展即可获得交叉编译头文件路径的 IntelliSense。

> `compile_commands.json` 含本机绝对路径，默认不提交。

## 资源占用

| 构建 | Flash | RAM |
| --- | --- | --- |
| 320×240 横屏（默认） | ≈ 44KB（8.4%） | ≈ 167KB（85.2%，主要为显示帧缓冲） |
| 80×160 小屏 | ≈ 43KB | ≈ 39KB（20%） |

## 编译宏速查

| 宏 | 用途 |
| --- | --- |
| `-DLCD_TYPE=n` | 屏幕型号（0/1/2/3） |
| `-DLCD_MADCTL=0xA0` | 显示方向修正 |
| `-DLCD_X_OFFSET=` / `-DLCD_Y_OFFSET=` | 显示偏移修正 |
| `-DPIN_VIBRATION=PAx` | 震动 / 滚珠开关引脚 |
| `-DBTN_UP_PIN=` / `-DBTN_DOWN_PIN=` / `-DBTN_OK_PIN=` | 按键版引脚覆盖 |
| `-DTIPID_TH_C210=` / `-DTIPID_TH_C245=` | 手柄 ID 判定阈值覆盖 |
| `-DVTIP_LO_24=` / `-DVTIP_HI_24=` / `-DVTIP_LO_48=` / `-DVTIP_HI_48=` | 电压窗口覆盖（V） |
| `-DNOMINAL_VBUS=xx` | 电压前馈标称电压覆盖 |

## 提交与许可

[MIT License](https://github.com/hongligongsi/C245_C470_C210_T12_HLW_Station/blob/main/LICENSE) © srh

上一章：[故障排查](Troubleshooting)　|　返回 [首页](Home)
*（内容由AI生成，仅供参考）*
