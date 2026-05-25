# LaTeX 美化渲染师（文游/对话气泡专用）

![Version](https://img.shields.io/badge/version-1.0.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Platform](https://img.shields.io/badge/platform-Xiaohongshu-red)

根据自然语言描述，一键生成小红书可用的 LaTeX 数学环境代码，用于渲染美化的对话气泡、状态标签、时间戳和语音转文字卡片。

## 两个版本

| 版本 | 目录 | 适用场景 |
|------|------|----------|
| **基础版** | `latex-beauty-renderer/` | 小红书等平台，仅支持 `\[...\]` 数学环境 |
| **增强版** | `latex-beauty-renderer-advanced/` | 完整 LaTeX 发行版（TeXLive/MiKTeX），支持 tikz/fancybox/xcolor 等宏包 |

## 快速开始

### 基础版（CodeBuddy Skill）

将 `latex-beauty-renderer/` 导入为 skill，然后直接描述样式：

```
浅粉色圆角气泡，深灰色文字，右侧有个红色"吃醋"状态，底部显示灰色时间戳 20:38
```

即可获得可复制的 LaTeX 代码。

### 增强版（完整 LaTeX）

需要本地安装 TeXLive 或 MiKTeX，支持：
- `\usepackage{tikz}` — 真正的圆角、阴影、渐变
- `\usepackage{fancybox}` — 椭圆框、双线框、阴影框
- `\usepackage{xcolor}` — 扩展颜色支持

## 示例效果

### 基础版输出

```latex
\[
\colorbox{#F5F5F5}{
  \textcolor{black}{\textsf{你今天晚上有空吗？}}
}
\]
\[
\hspace{7.5em} \scriptsize\color{#A0A0A0} \textsf{20:38}
\]
```

### 增强版输出

```latex
\begin{tikzpicture}
  \node[fill=#FFE4E1, rounded corners=8pt,
        drop shadow={shadow xshift=2pt, shadow yshift=-2pt},
        text=#555555, font=\sffamily, inner sep=12pt] {
    你今天晚上有空吗？
  };
\end{tikzpicture}
```

## 项目结构

```
latex-beauty-renderer/
├── SKILL.md                        # 基础版 skill 主文件
├── references/
│   ├── color-mappings.md           # 颜色映射表（7大色系 + 5套配色方案）
│   └── latex-commands.md           # LaTeX 命令参考 + 6个通用模板

latex-beauty-renderer-advanced/
├── SKILL.md                        # 增强版 skill 主文件
└── references/
    ├── color-mappings.md           # 增强版颜色映射（含 xcolor 定义）
    ├── latex-commands.md           # 完整 LaTeX 命令参考
    └── tikz-templates.md           # TikZ 模板库（圆角气泡/阴影/渐变等）
```

## 许可证

MIT License — 详见 [LICENSE](LICENSE)
