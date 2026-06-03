# SpriteSheet Forge

SpriteSheet Forge 是一个轻量级 Python CLI 工具集，用于处理 AI 生成的游戏图标图集。

它主要解决一个常见问题：很多 AI 生图工具很难稳定生成真正透明背景的素材，即使提示词里写了 transparent background，最终图片也常常带有白底、黑底、棋盘格、灰边或半透明脏边。SpriteSheet Forge 通过“同一素材的深色背景版本 + 浅色背景版本”做差分，反推出透明背景 PNG，再继续清理网格线并切分图标。

处理流程：

1. 根据同一图集的深色/浅色背景渲染版本进行差分去背景；
2. 检测并清理图集中的网格分割线；
3. 将整张图集切分为居中的透明 PNG 图标资源。

> 这不是通用抠图工具。  
> 它最适合处理“同一张图集以完全相同的内容和布局分别渲染在深色背景、浅色背景上”的素材。两张输入图必须尺寸一致、主体位置一致，并且主体内容基本相同。

## 功能特性

- 基于深色/浅色配对图片的差分去背景
- 网格分割线检测与清理
- 自动按行列切分图集
- 自动将主体居中到统一透明画布
- 可选固定输出尺寸，例如 `96` 或 `128x128`
- 可选名称文件，控制输出 PNG 文件名
- 输出 CSV manifest 与 grid-scan 调试记录
- 提供高级阈值参数，便于适配不同风格的图集

## 双背景素材获取方式

推荐使用 `gpt-image-2` 生成配对素材：

1. 先生成一张纯白背景或纯黑背景的图标图集，例如提示 AI 使用 `pure white background` 或 `pure black background`。
2. 将这张图作为 `gpt-image-2` 的输入图。
3. 要求 AI 保持图标内容、位置、尺寸和布局不变，只把背景改成另一种纯色背景。
4. 得到一张黑底图和一张白底图后，再交给 `remove_diff_background.py` 生成透明背景图。

示例提示思路：

```text
Keep the icons, layout, scale, and positions exactly the same.
Only change the background to pure white.
Do not move or redraw the icons.
```

实际使用时，深色/浅色背景不一定必须是纯黑/纯白，但背景差异越稳定、主体越一致，差分去背景效果越好。

## 安装

需要 Python 3.10+ 和 Pillow。

```bash
python -m pip install Pillow
```

如果你使用 `uv`，也可以不预先安装依赖，直接运行：

```bash
uv run --with pillow python remove_diff_background.py --help
uv run --with pillow python slice_icon_sheet.py --help
```

PowerShell 示例：

```powershell
uv run --with pillow python .\remove_diff_background.py --help
uv run --with pillow python .\slice_icon_sheet.py --help
```

开发和示例验证：

```bash
python -m pip install -e .
python remove_diff_background.py --dark examples/黑色背景.png --light examples/白色背景.png --output examples/transparent_sheet.png
python slice_icon_sheet.py --input examples/transparent_sheet.png --output-dir examples/icons --cols 4 --rows 4 --scan-radius 64 --cut-search-radius 80 --clear-neighbor-radius 3 --cleaned-output examples/transparent_sheet_cleaned.png
```

## 快速开始

推荐流程：

```text
AI 生成的黑底图集 + gpt-image-2 得到的白底图集
        -> remove_diff_background.py
        -> 透明背景整图
        -> slice_icon_sheet.py
        -> 单个透明 PNG 图标
```

### 1. 差分去背景

Bash：

```bash
python remove_diff_background.py \
  --dark examples/黑色背景.png \
  --light examples/白色背景.png \
  --output output/transparent_sheet.png
```

PowerShell：

```powershell
python .\remove_diff_background.py `
  --dark .\examples\黑色背景.png `
  --light .\examples\白色背景.png `
  --output .\output\transparent_sheet.png
```

常用参数：

- `--dark`：深色背景版本图片。
- `--light`：浅色背景版本图片。
- `--output`：输出透明 PNG 路径。
- `--diff-bucket-size`：统计深浅图像素差值时的量化桶大小，默认 `4`。
- `--min-background-diff`：寻找背景主峰时忽略过小差值，默认 `24`。
- `--background-diff-tolerance`：筛选背景候选像素时允许的单通道差值误差，默认 `10`。
- `--solid-diff-threshold`：深浅图差异很小时视为主体并保留不透明，默认 `14`。

输入要求：

- 两张图尺寸完全一致；
- 两张图内主体位置完全一致；
- 背景颜色不同，主体内容基本相同；
- 优先使用黑底/白底或深底/浅底组合。

### 2. 清理分割线并切图

Bash：

```bash
python slice_icon_sheet.py \
  --input output/transparent_sheet.png \
  --output-dir output/icons \
  --cols 4 \
  --rows 4 \
  --names-file examples/names.txt \
  --cleaned-output output/transparent_sheet_cleaned.png
```

PowerShell：

```powershell
python .\slice_icon_sheet.py `
  --input .\output\transparent_sheet.png `
  --output-dir .\output\icons `
  --cols 4 `
  --rows 4 `
  --names-file .\examples\names.txt `
  --cleaned-output .\output\transparent_sheet_cleaned.png
```

如果不提供名称文件，会使用 `--prefix` 和 `--start-index` 自动命名：

```bash
python slice_icon_sheet.py \
  --input output/transparent_sheet.png \
  --output-dir output/icons \
  --cols 4 \
  --rows 4 \
  --prefix icon \
  --start-index 1
```

常用参数：

- `--input`：透明背景整图。
- `--output-dir`：单图输出目录。
- `--cols` / `--rows`：图集列数与行数，默认 `4 x 4`，必须大于 `0`。
- `--names-file`：每行一个输出文件名，不需要写 `.png`。
- `--max-items`：只输出前 N 个格子，适合最后一张素材不足整页的情况。
- `--cleaned-output`：保存去除分割线后的整张透明图。
- `--manifest-output`：自定义输出清单 CSV 路径，默认在输出目录生成 `icon_manifest.csv`。
- `--grid-scan-output`：自定义分割线扫描记录 CSV 路径，默认在输出目录生成 `grid_scan.csv`。
- `--output-size`：指定最终画布尺寸，例如 `96` 或 `128x128`。
- `--no-center`：关闭主体自动居中。

## 高级参数

分割线检测默认适合低饱和、规则网格线。如果素材风格不同，可以调整：

- `--scan-radius`：在理论网格边界附近扫描的像素范围，默认 `16`。
- `--cut-search-radius`：在理论切割边界附近搜索空白线的范围，默认 `24`。
- `--clear-neighbor-radius`：清理检测到的分割线时额外清理的相邻行/列半径，默认 `1`。
- `--line-saturation-threshold`：像素被视为“分割线风格”的最大饱和度，默认 `0.32`。
- `--line-like-ratio-threshold`：一行/列被视为分割线所需的线状像素比例，默认 `0.18`。
- `--subject-alpha-threshold`：主体居中时被视为主体的最小 alpha，默认 `16`。
- `--blank-alpha-threshold`：网格扫描时被视为非空的最小 alpha，默认 `8`。

如果主体被误删，通常可以提高 `--line-like-ratio-threshold` 或降低 `--clear-neighbor-radius`。如果分割线残留，通常可以增加 `--scan-radius`、`--cut-search-radius` 或 `--clear-neighbor-radius`。

### 分割线没有去干净

有些 AI 生成的图集并不是严格等分，分割线可能相对理论网格位置偏移较多。默认 `--scan-radius 16` 只会在理论边界附近小范围扫描，遇到这种情况可能漏掉某些横线或竖线。

可以先尝试扩大扫描和切割搜索范围：

```bash
python slice_icon_sheet.py \
  --input examples/transparent_sheet.png \
  --output-dir examples/icons \
  --cols 4 \
  --rows 4 \
  --scan-radius 64 \
  --cut-search-radius 80 \
  --clear-neighbor-radius 3 \
  --cleaned-output examples/transparent_sheet_cleaned.png
```

PowerShell：

```powershell
python .\slice_icon_sheet.py `
  --input .\examples\transparent_sheet.png `
  --output-dir .\examples\icons `
  --cols 4 `
  --rows 4 `
  --scan-radius 64 `
  --cut-search-radius 80 `
  --clear-neighbor-radius 3 `
  --cleaned-output .\examples\transparent_sheet_cleaned.png
```

如果仍有细线残留，继续逐步增加 `--scan-radius` 和 `--cut-search-radius`。如果图标边缘被一起清掉，则回退 `--clear-neighbor-radius`，或提高 `--line-like-ratio-threshold`。

## 名称文件格式

`--names-file` 使用 UTF-8 文本文件，每行一个输出文件名：

```text
warrior
archer
mage
tank
```

规则：

- 空行会被忽略；
- 以 `#` 开头的行会被忽略；
- 可以写 `warrior.png`，脚本会自动取文件主名 `warrior`；
- 名称数量必须不少于实际输出数量；
- 输出范围内不能有重复名称，否则后面的 PNG 会覆盖前面的文件，脚本会直接报错；
- 文件名顺序必须与素材格子顺序一致，按从左到右、从上到下读取。

## 使用 examples 验证

```bash
python remove_diff_background.py \
  --dark examples/黑色背景.png \
  --light examples/白色背景.png \
  --output examples/transparent_sheet.png

python slice_icon_sheet.py \
  --input examples/transparent_sheet.png \
  --output-dir examples/icons \
  --cols 4 \
  --rows 4 \
  --scan-radius 64 \
  --cut-search-radius 80 \
  --clear-neighbor-radius 3 \
  --cleaned-output examples/transparent_sheet_cleaned.png
```

PowerShell：

```powershell
python .\remove_diff_background.py `
  --dark .\examples\黑色背景.png `
  --light .\examples\白色背景.png `
  --output .\examples\transparent_sheet.png

python .\slice_icon_sheet.py `
  --input .\examples\transparent_sheet.png `
  --output-dir .\examples\icons `
  --cols 4 `
  --rows 4 `
  --scan-radius 64 `
  --cut-search-radius 80 `
  --clear-neighbor-radius 3 `
  --cleaned-output .\examples\transparent_sheet_cleaned.png
```

## 开源提示

发布到 GitHub 前，建议补充你希望采用的开源许可证文件，例如 MIT、Apache-2.0 或 GPL 系列。许可证会影响别人能如何使用、修改和分发这个工具。
