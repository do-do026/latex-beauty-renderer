# 颜色映射表（增强版）

基础颜色映射同基础版，参见 `latex-beauty-renderer/references/color-mappings.md`。

## xcolor 增强能力

增强版使用 `\usepackage[table,dvipsnames,svgnames]{xcolor}`，支持：

### 1. 颜色混合语法

```latex
\color{red!50}           % 50% 红色（半透明红）
\color{red!50!blue}      % 50% 红色 + 50% 蓝色 = 紫色
\color{red!30!white}     % 30% 红色 + 70% 白色 = 粉红
\color{bg!80!black}      % 80% 背景色 + 20% 黑色 = 暗化
```

### 2. TikZ 节点中的颜色

```latex
\node[fill=bg!50, text=black!70] {...};
\node[top color=red!80, bottom color=red!40] {...};  % 渐变
\node[draw=red!70!black, fill=white] {...};           % 边框+填充
```

### 3. dvipsnames 预定义颜色（68种）

常用：
| 颜色名 | 视觉效果 |
|--------|----------|
| `Magenta` | 品红 |
| `Cerulean` | 蔚蓝 |
| `LimeGreen` | 柠绿 |
| `Goldenrod` | 金菊 |
| `Salmon` | 鲑鱼粉 |
| `TealBlue` | 青色 |
| `Orchid` | 兰花紫 |

### 4. 透明度

```latex
% TikZ 节点透明度
\node[fill=red, opacity=0.3] {...};
\node[fill=red, text opacity=1] {...};  % 仅背景透明

% 阴影透明度
drop shadow={opacity=0.25}
```

## 场景配色（含渐变方案）

### 深邃夜空
- 顶部: `#2C1654` (深紫)
- 底部: `#0D0221` (暗黑)
- 文字: `#FFFFFF`
- 标签: `#FFD700` (金色)

### 日落暖光
- 顶部: `#FF6B35` (橙红)
- 底部: `#F7C59F` (暖粉)
- 文字: `#2D1B00`
- 标签: `#8B4513`

### 薄荷清新
- 背景: `#E8F5E9` → `#C8E6C9` (渐变)
- 文字: `#2E7D32`
- 标签: `#66BB6A`

### 赛博朋克
- 顶部: `#FF00FF` (洋红)
- 底部: `#00FFFF` (青)
- 文字: `#FFFFFF`
- 标签: `#FFD700`
- 节点: `inner sep=16pt, rounded corners=4pt`

## \definecolor 推荐格式

```latex
% 在 preamble 中统一定义
\definecolor{bubblebg}{HTML}{FFE4E1}    % 气泡背景
\definecolor{bubbletext}{HTML}{555555}   % 气泡文字
\definecolor{statustag}{HTML}{FF3333}    % 状态标签
\definecolor{timestmp}{HTML}{A0A0A0}     % 时间戳
\definecolor{borderline}{HTML}{CCCCCC}   % 边框线
```
