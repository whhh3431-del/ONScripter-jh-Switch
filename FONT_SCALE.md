# 字体缩放（文字放大）

在 wetor/ONScripter-jh-Switch 基础上加入的对话文字缩放功能，实现方式移植自
ONScripter-Plus（`matthewn4444/onscripter-engine-android`）的
`FontInfo::updateFontScaling()`。

## 原理

脚本通过 `setwindow` 指定文本框的列数、行数、字号和字距。本功能在读取这些值之后：

1. 保留脚本给的**原始值**（`og_font_size_xy` / `og_num_xy` / `og_pitch_xy`）；
2. 把实际字号乘以缩放系数，字距随之调整；
3. **保持行数和行距不变**，只重新计算每行字数：

```
num_x = floor(og_num_x * og_pitch_x / scaled_pitch_x)
num_y = og_num_y
```

这样文本框的像素尺寸完全不变，不会把文字顶出窗口或屏幕。每页能显示的字数会变少，
由引擎原有的翻页逻辑（`getRemainingLine()`）消化——表现为翻页变频繁，而不是丢字。

> 这一点与 ONScripter-Plus 的原始实现不同。Plus 会按比例增加行数来维持总字数容量，
> 但那只适合全屏文本框；像 CROSS†CHANNEL 这种底部 4 行固定窗口，行数一增加就会
> 超出 600 像素高的屏幕底边，最后一行看不见。

## 使用

### 运行时指定（推荐）

在游戏目录放一个 `ons_args` 文件（与 `nscript.dat` / `0.txt` 同级），内容例如：

```
-fontscale 1.25
```

支持 1.0 到 3.0，超出范围会被夹到边界值。没有 `ons_args` 或没有这一项时，
使用编译期默认值 1.0（即原版行为）。

### 编译期写死

`src/onsyuri/FontInfo.h`：

```c
#ifndef ONS_FONT_SCALE_DEFAULT
#define ONS_FONT_SCALE_DEFAULT 1.0   // 改成 1.25 等
#endif
```

只想给某个游戏固定一个值时，改这里最省事；`ons_args` 里的值会覆盖它。

## 拉伸全屏（4:3 → 16:9）

- 启动时固定拉伸：在 `ons_args` 里加一行 `-fullscreen2`
- 运行中切换：**同时按住 ZL + ZR 约 0.3 秒**

拉伸会把 4:3 画面横向拉宽约 33%，人物和 CG 会变宽；默认的等比放大（左右黑边）比例是准的。
单独按 ZL / ZR 仍然是翻页，不受影响。

## 侧边文本面板

当画面保持原比例时，游戏会**靠左放置**，右侧腾出约 320px（掌机）的面板，
显示当前这页对话的缩小版文本。字号约 **28px（≈3mm）**，底座模式按比例放大。

- 每行固定 **10 个全角字符**，超出自动换行（逐行渲染，不依赖 TTF 的换行）
- 运行中 **按 ZR 切换显示/隐藏**（松开 ZR 时生效，不会和 ZL+ZR 拉伸组合冲突）
- 默认开启；加 `-nosidetext` 关闭
- 文本来自引擎的“当前页”，所以会随文字逐字出现
- 拉伸模式（`-fullscreen2` 或 ZL+ZR）下没有黑边，面板自动隐藏
- 黑边宽度不足 80 像素时不显示

## 存档兼容

- 存盘写入的是**未缩放**的原始值，所以本版本与官方 wetor 版本的存档互相通用；
- 用不同缩放系数读取同一份存档也能正常恢复，几何参数会按当前系数重新计算。

## 已知限制

1. **行距不放大**：为保持文本框高度不变，行距沿用脚本原值。系数越大，行与行之间越紧；
   超过约 1.3 倍后可能出现轻微重叠，建议 1.15–1.25。
2. **每页字数变少**：翻页会比原版频繁，这是保持窗口几何不变的代价，不会丢字。
3. **菜单字体不缩放**，与 Plus 行为一致，只放大对话文字。
4. **西文比例字体**的换行仍走引擎原有逻辑，未额外适配。
5. 存档里记录的是原始字号，因此把存档拿到未打补丁的旧版本也能读取。

## 修改点

| 文件 | 内容 |
|---|---|
| `FontInfo.h/.cpp` | 新增缩放字段与 `setFontParametersForScaling` / `updateFontScaling` |
| `ONScripter_command.cpp` | `setwindow` 改为经缩放函数设置字体 |
| `ONScripter_file2.cpp` | 读档重新套用缩放；存档写入原始值 |
| `ONScripter.cpp` | `resetSentenceFont` 的默认字体也套用缩放 |
| `onscripter_main.cpp` | 新增 `-fontscale` 选项，`ons_args` 上限 16→32 项 |
