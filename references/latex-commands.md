# LaTeX 命令参考手册

## 核心命令速查表

### 背景框
| 效果 | 命令 | 示例 |
|------|------|------|
| 纯色背景 | `\colorbox{颜色}{内容}` | `\colorbox{#FFE4E1}{你好}` |
| 带边框背景 | `\fcolorbox{边框色}{底色}{内容}` | `\fcolorbox{#FF3333}{#FFF}{文字}` |
| 无颜色背景（透明） | 直接用文字，不包裹 | — |
| 方框 | `\boxed{\text{内容}}` | `\boxed{\text{标题}}` |

### 文字样式
| 效果 | 命令 | 示例 |
|------|------|------|
| 彩色文字 | `\textcolor{颜色}{文字}` | `\textcolor{#FF3333}{吃醋}` |
| 无衬线字体 | `\textsf{文字}` | `\textsf{哈喽}` |
| 衬线字体 | `\textrm{文字}` | `\textrm{哈喽}` |
| 微小字 | `\tiny 文字` | `\tiny 标签` |
| 超小字 | `\scriptsize 文字` | `\scriptsize 时间戳` |
| 小字 | `\small 文字` | — |
| 大字 | `\large 文字` | `\large 标题` |
| 更大字 | `\Large 文字` | — |
| 粗体 | `\textbf{文字}` | — |

### 布局控制
| 效果 | 命令 | 示例 |
|------|------|------|
| 右对齐 | `\hfill 内容` | `\hfill \scriptsize 20:38` |
| 水平空格 | `\hspace{长度}` | `\hspace{7.5em}` |
| 负空格（缩进） | `\hspace{-0.3em}` | 让元素靠得更近 |
| 缩放 | `\scalebox{比例}{内容}` | `\scalebox{0.5}{吃醋}` |
| 垂直偏移 | `\raisebox{偏移量}{内容}` | `\raisebox{0.4em}{😊}` |
| 换行 | `\\` or `\newline` | 在 tabular 或段落中 |
| 居中环境 | `\begin{center}...\end{center}` | — |

### 多行排版
表格方式（推荐用于多行结构）：
```latex
\begin{tabular}{c}
  第一行 \\
  第二行 \\
  第三行
\end{tabular}
```

对齐选项：`c` 居中, `l` 左对齐, `r` 右对齐, `p{宽度}` 固定宽度自动换行。

### 自定义颜色
```latex
\definecolor{名称}{HTML}{RRGGBB}
```
定义后使用：`\colorbox{名称}{内容}` 或 `\textcolor{名称}{文字}`

## 通用模板

### 模板1：基础对话气泡
```latex
\[
\colorbox{背景色}{
  \textcolor{文字色}{\textsf{对话内容}}
}
\]
```

### 模板2：带状态标签的气泡
```latex
\[
\colorbox{背景色}{
  \textcolor{文字色}{\textsf{对话内容}}
  \hfill
  \scalebox{0.5}{\textcolor{标签色}{\textsf{状态文字}}}
}
\]
```

### 模板3：带时间戳的气泡
```latex
\[
\colorbox{背景色}{
  \textcolor{文字色}{\textsf{对话内容}}
}
\]
\[
\hspace{7.5em} \scriptsize\color{灰色} \textsf{时间}
\]
```

### 模板4：语音转文字卡片
```latex
\[
\colorbox{背景色}{
  \textsf{🎤 转写文字内容 \hfill \scriptsize 0:08/0:12}
}
\]
```

### 模板5：复杂状态栏（黑红风+表情）
```latex
\[
\textcolor{深红}{\textcolor{浅粉}{\textsf{昵称 \tiny}}}
\hspace{-0.3em}
\raisebox{0.4em}{\textsf{😊}}
\hspace{-0.5em}
\scalebox{0.5}{\textcolor{红色}{\textsf{状态标签}}}
\]
```

### 模板6：多行对话内容
```latex
\[
\colorbox{背景色}{
  \textcolor{文字色}{\textsf{
    \begin{tabular}{c}
      第一行内容 \\
      第二行内容
    \end{tabular}
  }}
}
\]
```

## 小红书平台限制
- 必须使用 `\[ ... \]` 包裹，不可用 `$...$` 或 `$$...$$`
- 不支持 `\usepackage`，颜色必须直接用 hex 或预定义颜色名
- 不支持 `tikz`、`pstricks` 等高级绘图包
- 不支持 `\ovalbox`、`\doublebox` 等 fancybox 宏包（平台限制）
- 系统自带颜色名可用：`black`, `white`, `red`, `blue`, `green`, `yellow`, `cyan`, `magenta`, `gray`
- 推荐统一使用 hex 颜色以获得一致效果
- emoji 可以直接在 `\textsf{}` 或 `\raisebox{}` 中使用
