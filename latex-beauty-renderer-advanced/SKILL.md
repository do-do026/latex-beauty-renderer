---
name: latex-beauty-renderer-advanced
description: "LaTeX 美化渲染师增强版 - 支持 tikz/fancybox/xcolor 等完整宏包。当用户需要真正的圆角、阴影、渐变、椭圆框等高级视觉效果时使用此版本。适用于本地 TeXLive/MiKTeX 环境，生成的代码可直接编译为 PDF 或 PNG。Trigger phrases include: LaTeX宏包, tikz气泡, fancybox, 圆角阴影, 渐变效果, 椭圆框, 双线框, 编译PDF, 完整LaTeX."
---

# LaTeX 美化渲染师 · 增强版（完整宏包）

## 概述

增强版支持完整的 LaTeX 宏包生态，包括 `tikz`（真正的圆角/阴影/渐变）、`fancybox`（椭圆框/双线框/阴影框）、`xcolor`（扩展颜色）等。生成的代码需要在本地安装 TeXLive 或 MiKTeX 后编译。

**与基础版的关键区别：**

| 特性 | 基础版 | 增强版 |
|------|--------|--------|
| 运行环境 | 小红书 `\[...\]` 数学环境 | 本地 LaTeX 编译器 |
| 圆角 | ❌ 仅颜色模拟 | ✅ tikz `rounded corners` |
| 阴影 | ❌ 不支持 | ✅ tikz `drop shadow` |
| 渐变 | ❌ 不支持 | ✅ tikz `shading` |
| 椭圆框 | ❌ 不支持 | ✅ `\ovalbox` |
| 双线框 | ❌ 不支持 | ✅ `\doublebox` |
| 阴影框 | ❌ 不支持 | ✅ `\shadowbox` |
| 输出格式 | 复制粘贴文本 | PDF / PNG |

## 工作流程

1. **解析输入**：提取颜色、形状、布局、内容、状态标签、时间戳等
2. **判断复杂度**：
   - 简单气泡 → 用 `fancybox` 命令（`\colorbox`、`\shadowbox` 等）
   - 需要圆角/阴影/渐变 → 用 `tikz` 绘制
3. **生成完整文档**：输出含 `\documentclass`、`\usepackage` 和 `\begin{document}` 的完整 `.tex` 文件
4. **可选：提供编译命令**：`pdflatex` 或 `xelatex` 编译指令

## 默认 Preamble（文档头部）

所有输出必须包含以下核心宏包：

```latex
\documentclass[12pt,a4paper]{article}

% 中文支持
\usepackage[UTF8]{ctex}

% 颜色
\usepackage[table,dvipsnames,svgnames]{xcolor}

% 页面设置
\usepackage[margin=1cm]{geometry}
\usepackage{setspace}

% TikZ 绘图
\usepackage{tikz}
\usetikzlibrary{shadows,shadings,positioning,backgrounds,calc,arrows.meta,fit}

% 高级框
\usepackage{fancybox}

% 字体
\usepackage{fontspec}
\setmainfont{Noto Sans CJK SC}

\begin{document}
  % 内容放这里
\end{document}
```

## 输出规范

### 生成规则

1. 必须输出**完整的可编译 `.tex` 文件**，包含 preamble 和 document 环境
2. 每个气泡/卡片之间用 `\vspace{1em}` 分隔
3. 颜色统一用 `\definecolor` 在 preamble 中定义
4. 字体默认无衬线 `\sffamily`
5. 若用户只需要代码片段而非完整文档，明确告知并提供两种选项
6. 输出后附带编译命令：`xelatex output.tex`

### 代码片段的输出（可选项）

若用户明确只需要片段，用以下格式包裹：

```latex
% --- Preamble 需要 ---
% \usepackage{tikz}
% \usetikzlibrary{shadows}
% \usepackage{xcolor}
% --- 内容 ---
\begin{tikzpicture}
  ...
\end{tikzpicture}
```

## 模板库（按复杂度分级）

### Level 1：fancybox 快速实现

适合简单需求，不需要圆角/阴影。

#### 椭圆框
```latex
\definecolor{bg}{HTML}{FFE4E1}
\definecolor{txt}{HTML}{555555}
\definecolor{tag}{HTML}{FF3333}

\ovalbox{
  \colorbox{bg}{
    \sffamily\color{txt}
    对话内容
    \hfill
    \scalebox{0.5}{\color{tag}\sffamily 状态标签}
  }
}
```

#### 阴影框
```latex
\shadowbox{
  \colorbox{bg}{
    \sffamily\color{txt}
    带阴影的对话气泡
  }
}
```

#### 双线框（强调）
```latex
\doublebox{
  \colorbox{#FFF8E1}{
    \sffamily\color{#333333}
    ⚠️ 系统提示：重要消息
  }
}
```

### Level 2：tikz 基础气泡

#### 纯色圆角气泡
```latex
\begin{tikzpicture}
  \node[
    fill=bg,           % 背景色
    rounded corners=8pt,% 圆角半径
    text=txt,           % 文字色
    font=\sffamily,     % 无衬线字体
    inner sep=12pt,     % 内边距
    text width=8cm,     % 最大宽度（自动换行）
  ] (bubble) {
    对话内容文字
  };
\end{tikzpicture}
```

#### 带边框的圆角气泡
```latex
\begin{tikzpicture}
  \node[
    fill=bg,
    draw=border,        % 边框色
    line width=1.5pt,   % 边框宽度
    rounded corners=10pt,
    text=txt,
    font=\sffamily,
    inner sep=12pt,
    text width=8cm,
  ] (bubble) {
    对话内容文字
  };
\end{tikzpicture}
```

### Level 3：tikz 高级效果

#### 带阴影的圆角气泡 ⭐
```latex
\begin{tikzpicture}
  \node[
    fill=bg,
    rounded corners=12pt,
    drop shadow={
      shadow xshift=3pt,
      shadow yshift=-3pt,
      opacity=0.3,
      shadow blur radius=4pt,
    },
    text=txt,
    font=\sffamily\large,
    inner sep=14pt,
    text width=10cm,
  ] (bubble) {
    带真实阴影效果的对话气泡
  };
\end{tikzpicture}
```

#### 渐变背景气泡
```latex
\begin{tikzpicture}
  \node[
    top color=bg,        % 顶部颜色
    bottom color=bg!70!black,  % 底部颜色（混合暗色）
    rounded corners=12pt,
    text=white,
    font=\sffamily\large,
    inner sep=14pt,
    text width=10cm,
  ] (bubble) {
    渐变背景的对话气泡
  };
\end{tikzpicture}
```

#### 圆角气泡 + 右侧状态标签 ⭐
```latex
\begin{tikzpicture}
  % 主气泡
  \node[
    fill=bg,
    rounded corners=12pt,
    drop shadow={shadow xshift=2pt, shadow yshift=-2pt, opacity=0.2},
    text=txt,
    font=\sffamily,
    inner sep=14pt,
    text width=9cm,
  ] (bubble) {
    对话内容文字内容
  };

  % 右上角状态标签
  \node[
    fill=tag,
    rounded corners=4pt,
    text=white,
    font=\sffamily\tiny,
    inner sep=2pt,
    right=2pt of bubble.north east,
    anchor=north west,
  ] {吃醋};
\end{tikzpicture}
```

#### 圆角气泡 + 底部时间戳 ⭐
```latex
\begin{tikzpicture}
  % 主气泡
  \node[
    fill=bg,
    rounded corners=12pt,
    text=txt,
    font=\sffamily,
    inner sep=14pt,
    text width=9cm,
  ] (bubble) {
    对话内容文字
  };

  % 底部右侧时间戳
  \node[
    font=\sffamily\scriptsize,
    text=gray,
    below left=4pt of bubble.south east,
    anchor=north east,
  ] {20:38};
\end{tikzpicture}
```

### Level 4：完整卡片/面板

#### 语音转文字卡片（完整版）⭐
```latex
\begin{tikzpicture}
  % 主卡片背景
  \node[
    fill=#F0F0F0,
    rounded corners=10pt,
    inner sep=12pt,
    text width=10cm,
    minimum height=2cm,
  ] (card) {};

  % 麦克风图标
  \node[font=\Large, left=4pt of card.west, anchor=west] at (card.west) {🎤};

  % 转写文字
  \node[
    font=\sffamily,
    text=#555555,
    anchor=west,
  ] at ([xshift=1.8cm]card.west) {我在路上了哦};

  % 时长
  \node[
    font=\sffamily\scriptsize,
    text=#999999,
    anchor=east,
  ] at ([xshift=-0.5cm]card.east) {0:08/0:12};

  % 时间戳
  \node[
    font=\sffamily\scriptsize,
    text=#A0A0A0,
    below left=4pt of card.south east,
    anchor=north east,
  ] {20:38};
\end{tikzpicture}
```

#### 叙事面板（带标题栏）
```latex
\begin{tikzpicture}
  % 标题栏
  \node[
    fill=#1E3A5F,
    rounded corners=8pt,
    text=white,
    font=\sffamily\large\bfseries,
    inner sep=10pt,
    text width=10cm,
  ] (title) {系统提示};

  % 内容区
  \node[
    fill=#E8ECF1,
    rounded corners=8pt,
    text=#333333,
    font=\sffamily,
    inner sep=12pt,
    text width=10cm,
    below=0pt of title,
  ] (content) {
    你已进入新地图「迷雾森林」\\
    请做好战斗准备
  };

  % 时间戳
  \node[
    font=\sffamily\scriptsize,
    text=#A0A0A0,
    below right=4pt of content.south east,
  ] {2026-05-25 10:30};
\end{tikzpicture}
```

## 颜色映射（增强版）

使用 `xcolor` 的 `\definecolor` 定义，支持颜色混合（如 `bg!70!black`）。

详细颜色表同基础版，参见 [颜色映射表](references/color-mappings.md)。

增强版额外支持的 xcolor 特性：
- **颜色混合**：`bg!70!black` = 70% 背景色 + 30% 黑色
- **透明度**：`opacity=0.3`（tikz 节点中）
- **预定义颜色名**：`Pink`, `LightSkyBlue`, `DarkSlateGray` 等 `dvipsnames` 中的颜色

## 示例

### 示例 1：控制欲恋人（tikz 圆角+阴影）

**输入**：黑红色系，圆角气泡，右侧显示缩小版红色"吃醋"标签，说话内容用白色字，带阴影效果。

**输出**：

```latex
\documentclass[12pt,a4paper]{article}
\usepackage[UTF8]{ctex}
\usepackage[table,dvipsnames,svgnames]{xcolor}
\usepackage[margin=1cm]{geometry}
\usepackage{tikz}
\usetikzlibrary{shadows,positioning}

\definecolor{deepred}{HTML}{8B3A3A}
\definecolor{lightpink}{HTML}{FFB3B3}
\definecolor{accent}{HTML}{FF3333}

\begin{document}
\begin{center}
\begin{tikzpicture}
  \node[
    fill=deepred,
    rounded corners=14pt,
    drop shadow={shadow xshift=2pt, shadow yshift=-2pt, opacity=0.4},
    inner sep=10pt,
  ] (bubble) {
    \sffamily\color{lightpink}哈喽 \hspace{-0.2em}
    \raisebox{0.2em}{😍}
  };

  \node[
    fill=accent,
    rounded corners=3pt,
    text=white,
    font=\sffamily\tiny,
    inner sep=2pt,
    right=3pt of bubble.north east,
    anchor=north west,
  ] {吃醋};
\end{tikzpicture}
\end{center}
\end{document}
```

### 示例 2：语音转文字卡片

**输入**：优雅的语音转文字卡片，浅灰背景，圆角带微阴影，左边麦克风图标，中间文字"我马上就到哦"，右侧显示时长 0:05/0:12，底部显示灰色时间戳 21:15。

**输出**：

```latex
\documentclass[12pt,a4paper]{article}
\usepackage[UTF8]{ctex}
\usepackage[table,dvipsnames,svgnames]{xcolor}
\usepackage[margin=1cm]{geometry}
\usepackage{tikz}
\usetikzlibrary{shadows,positioning}

\definecolor{cardbg}{HTML}{F0F0F0}
\definecolor{cardtext}{HTML}{555555}
\definecolor{timedim}{HTML}{999999}
\definecolor{tsgray}{HTML}{A0A0A0}

\begin{document}
\begin{center}
\begin{tikzpicture}
  % 卡片主体
  \node[
    fill=cardbg,
    rounded corners=10pt,
    drop shadow={shadow xshift=1pt, shadow yshift=-1pt, opacity=0.15},
    inner sep=14pt,
    text width=10cm,
    minimum height=1.8cm,
  ] (card) {};

  % 麦克风
  \node[font=\huge] at ([xshift=1.2cm]card.west) {🎤};

  % 转写文字
  \node[
    font=\sffamily\large,
    text=cardtext,
  ] at ([xshift=3.5cm]card.west) {我马上就到哦};

  % 时长
  \node[
    font=\sffamily\scriptsize,
    text=timedim,
    anchor=east,
  ] at ([xshift=-0.8cm]card.east) {0:05/0:12};

  % 底部时间戳
  \node[
    font=\sffamily\scriptsize,
    text=tsgray,
    below left=4pt of card.south east,
    anchor=north east,
  ] {21:15};
\end{tikzpicture}
\end{center}
\end{document}
```

### 示例 3：渐变风格对话

**输入**：紫色渐变背景，白色文字，圆角气泡带阴影，内容"今晚月色真美"。

**输出**：

```latex
\documentclass[12pt,a4paper]{article}
\usepackage[UTF8]{ctex}
\usepackage[margin=1cm]{geometry}
\usepackage{tikz}
\usetikzlibrary{shadows}

\definecolor{purpletop}{HTML}{9C27B0}
\definecolor{purplebot}{HTML}{6A1B9A}

\begin{document}
\begin{center}
\begin{tikzpicture}
  \node[
    top color=purpletop,
    bottom color=purplebot,
    rounded corners=14pt,
    drop shadow={shadow xshift=3pt, shadow yshift=-3pt, opacity=0.35},
    text=white,
    font=\sffamily\LARGE,
    inner sep=20pt,
  ] {
    今晚月色真美
  };
\end{tikzpicture}
\end{center}
\end{document}
```

## 编译指南

生成 `.tex` 文件后，使用以下命令编译：

```bash
# 推荐：XeLaTeX（支持中文 + emoji）
xelatex output.tex

# 备选：pdfLaTeX（仅英文）
pdflatex output.tex

# 转换为 PNG（需要 ImageMagick）
convert -density 300 output.pdf -quality 100 output.png
```

## 参考资源

- [颜色映射表](references/color-mappings.md) — 增强版颜色定义（含 xcolor 混合语法）
- [LaTeX 命令参考](references/latex-commands.md) — 完整 LaTeX 命令速查表
- [TikZ 模板库](references/tikz-templates.md) — 所有 tikz 模板的详细文档和变体
