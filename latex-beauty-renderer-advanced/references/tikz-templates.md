# TikZ 模板库

完整的可复用 TikZ 模板，每个模板可直接插入完整文档中使用。

## 模板 0：最小化文档骨架

```latex
\documentclass[12pt,a4paper]{article}
\usepackage[UTF8]{ctex}
\usepackage[table,dvipsnames,svgnames]{xcolor}
\usepackage[margin=1cm]{geometry}
\usepackage{tikz}
\usetikzlibrary{shadows,positioning,shadings}

\definecolor{bg}{HTML}{FFE4E1}
\definecolor{txt}{HTML}{555555}
\definecolor{tag}{HTML}{FF3333}
\definecolor{ts}{HTML}{A0A0A0}

\begin{document}
\begin{center}
  % === 模板内容放这里 ===
\end{center}
\end{document}
```

---

## 模板 1：基础圆角气泡 (simple-bubble)

```latex
\begin{tikzpicture}
  \node[
    fill=bg,
    rounded corners=12pt,
    text=txt,
    font=\sffamily,
    inner sep=14pt,
    text width=9cm,
  ] {
    {{CONTENT}}
  };
\end{tikzpicture}
```

**参数**：`{{CONTENT}}` = 对话文字内容

---

## 模板 2：带阴影的圆角气泡 (shadow-bubble)

```latex
\begin{tikzpicture}
  \node[
    fill=bg,
    rounded corners=12pt,
    drop shadow={
      shadow xshift=2pt,
      shadow yshift=-2pt,
      opacity=0.25,
      shadow blur radius=3pt,
    },
    text=txt,
    font=\sffamily,
    inner sep=14pt,
    text width=9cm,
  ] {
    {{CONTENT}}
  };
\end{tikzpicture}
```

**参数**：`{{CONTENT}}` = 对话文字内容

---

## 模板 3：气泡 + 状态标签 (bubble-with-tag)

```latex
\begin{tikzpicture}
  % 主气泡
  \node[
    fill=bg,
    rounded corners=12pt,
    drop shadow={shadow xshift=1pt, shadow yshift=-1pt, opacity=0.2},
    text=txt,
    font=\sffamily,
    inner sep=14pt,
    text width=9cm,
  ] (bubble) {
    {{CONTENT}}
  };

  % 右上角状态标签
  \node[
    fill=tag,
    rounded corners=3pt,
    text=white,
    font=\sffamily\tiny,
    inner sep=2pt,
    right=3pt of bubble.north east,
    anchor=north west,
  ] {{{TAG}}};
\end{tikzpicture}
```

**参数**：`{{CONTENT}}` = 对话内容，`{{TAG}}` = 状态标签文字（如"吃醋"、"撒娇"、"生气"）

---

## 模板 4：气泡 + 底部时间戳 (bubble-with-time)

```latex
\begin{tikzpicture}
  % 主气泡
  \node[
    fill=bg,
    rounded corners=12pt,
    drop shadow={shadow xshift=1pt, shadow yshift=-1pt, opacity=0.2},
    text=txt,
    font=\sffamily,
    inner sep=14pt,
    text width=9cm,
  ] (bubble) {
    {{CONTENT}}
  };

  % 时间戳
  \node[
    font=\sffamily\scriptsize,
    text=ts,
    below left=4pt of bubble.south east,
    anchor=north east,
  ] {{{TIME}}};
\end{tikzpicture}
```

**参数**：`{{CONTENT}}` = 对话内容，`{{TIME}}` = 时间（如 `20:38`）

---

## 模板 5：完整气泡（标签 + 时间戳）(full-bubble)

```latex
\begin{tikzpicture}
  % 主气泡
  \node[
    fill=bg,
    rounded corners=14pt,
    drop shadow={shadow xshift=2pt, shadow yshift=-2pt, opacity=0.25, shadow blur radius=3pt},
    text=txt,
    font=\sffamily,
    inner sep=14pt,
    text width=9cm,
  ] (bubble) {
    {{CONTENT}}
  };

  % 状态标签
  \node[
    fill=tag,
    rounded corners=3pt,
    text=white,
    font=\sffamily\tiny,
    inner sep=2pt,
    right=3pt of bubble.north east,
    anchor=north west,
  ] {{{TAG}}};

  % 时间戳
  \node[
    font=\sffamily\scriptsize,
    text=ts,
    below left=4pt of bubble.south east,
    anchor=north east,
  ] {{{TIME}}};
\end{tikzpicture}
```

**参数**：`{{CONTENT}}` = 内容，`{{TAG}}` = 标签，`{{TIME}}` = 时间

---

## 模板 6：语音转文字卡片 (voice-card)

```latex
\begin{tikzpicture}
  % 卡片背景
  \node[
    fill=bg,
    rounded corners=10pt,
    drop shadow={shadow xshift=1pt, shadow yshift=-1pt, opacity=0.15},
    inner sep=14pt,
    text width=10cm,
    minimum height=1.8cm,
  ] (card) {};

  % 麦克风图标
  \node[font=\huge] at ([xshift=1.2cm]card.west) {🎤};

  % 转写文字
  \node[
    font=\sffamily\large,
    text=txt,
  ] at ([xshift=3.8cm]card.west) {{{CONTENT}}};

  % 时长
  \node[
    font=\sffamily\scriptsize,
    text=ts,
    anchor=east,
  ] at ([xshift=-0.8cm]card.east) {{{DURATION}}};

  % 底部时间戳
  \node[
    font=\sffamily\scriptsize,
    text=ts,
    below left=4pt of card.south east,
    anchor=north east,
  ] {{{TIME}}};
\end{tikzpicture}
```

**参数**：`{{CONTENT}}` = 转写文字，`{{DURATION}}` = 时长（如 `0:08/0:12`），`{{TIME}}` = 时间戳

---

## 模板 7：渐变气泡 (gradient-bubble)

```latex
\begin{tikzpicture}
  \node[
    top color=topcol,
    bottom color=botcol,
    rounded corners=14pt,
    drop shadow={shadow xshift=2pt, shadow yshift=-2pt, opacity=0.35},
    text=white,
    font=\sffamily\LARGE,
    inner sep=18pt,
  ] {
    {{CONTENT}}
  };
\end{tikzpicture}
```

**参数**：`topcol`/`botcol` 需预先 `\definecolor`，`{{CONTENT}}` = 内容

---

## 模板 8：叙事面板 (narrative-panel)

```latex
\begin{tikzpicture}
  % 标题栏
  \node[
    fill=titlebg,
    rounded corners=8pt,
    text=white,
    font=\sffamily\large\bfseries,
    inner sep=10pt,
    text width=10cm,
  ] (title) {{{TITLE}}};

  % 内容区
  \node[
    fill=contentbg,
    rounded corners=8pt,
    text=contenttxt,
    font=\sffamily,
    inner sep=12pt,
    text width=10cm,
    below=0pt of title,
  ] (content) {
    {{CONTENT}}
  };

  % 时间戳
  \node[
    font=\sffamily\scriptsize,
    text=ts,
    below right=4pt of content.south east,
  ] {{{TIME}}};
\end{tikzpicture}
```

**参数**：`{{TITLE}}` = 标题，`{{CONTENT}}` = 内容（支持 `\\` 换行），`{{TIME}}` = 时间

---

## 模板 9：双气泡（对话）(dual-bubble)

```latex
\begin{tikzpicture}
  % 左侧气泡（对方）
  \node[
    fill=gray!15,
    rounded corners=10pt,
    text=gray!80,
    font=\sffamily,
    inner sep=10pt,
    text width=6cm,
  ] (left) {
    {{LEFT_CONTENT}}
  };

  % 右侧气泡（自己）
  \node[
    fill=bg,
    rounded corners=10pt,
    text=txt,
    font=\sffamily,
    inner sep=10pt,
    text width=6cm,
    below=12pt of left,
    xshift=4cm,
  ] (right) {
    {{RIGHT_CONTENT}}
  };
\end{tikzpicture}
```

---

## 模板 10：系统通知条 (system-banner)

```latex
\begin{tikzpicture}
  \node[
    fill=#FFF3E0,
    draw=#FF9800,
    line width=1pt,
    rounded corners=6pt,
    text=#E65100,
    font=\sffamily\small,
    inner sep=8pt,
    text width=10cm,
    align=center,
  ] {
    ⚠️ {{MESSAGE}}
  };
\end{tikzpicture}
```

**适用**：警告、提示、系统消息

---

## 使用方式

1. 选择模板
2. 替换 `{{PLACEHOLDER}}` 为实际内容
3. 确认颜色定义（`\definecolor`）在 preamble 中
4. 将模板插入 `\begin{center}...\end{center}` 中
5. 编译：`xelatex file.tex`
