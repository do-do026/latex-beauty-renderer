---
name: latex-beauty-renderer
description: "小红书文游对话气泡 LaTeX 美化渲染师。根据用户的自然语言描述（颜色、形状、排版、右侧状态标签、时间戳、语音转文字效果等），生成可直接复制到小红书等平台的 LaTeX 数学环境代码，用于渲染美化的对话气泡、状态栏、剧情面板等。This skill should be used when the user describes a chat bubble, dialogue box, status display, or voice-to-text card in natural language and wants LaTeX code output for Xiaohongshu-style beautification. Trigger phrases include: LaTeX气泡, 对话气泡, 美化代码, 渲染对话, 语音转文字卡片, 聊天框, 小说对话框, 文游气泡, 状态栏美化, 小红书排版."
---

# LaTeX 美化渲染师（文游/对话气泡专用）

## 概述

此技能将用户的自然语言样式描述转换为小红书平台兼容的 LaTeX 数学环境代码（`\[ ... \]` 格式），
用于渲染美观的对话气泡、状态标签、时间戳和语音转文字卡片。

## 工作流程

当用户描述一个对话气泡或卡片的样式时，按以下步骤处理：

1. **解析输入**：提取用户描述中的颜色、形状、布局、文字内容、状态标签、时间戳等元素
2. **查找映射**：根据 [颜色映射表](references/color-mappings.md) 将中文颜色描述转为 hex 值
3. **选择模板**：根据元素组合，从 [LaTeX 命令参考](references/latex-commands.md) 中选择最匹配的模板
4. **生成代码**：输出完整的 `\[ ... \]` 代码块，可直接复制使用

## 输入解析规则

### 识别内容类型

根据用户描述，判断属于以下哪种（可组合）：

- **对话气泡**：有背景色 + 文字内容 → 用 `\colorbox`
- **语音转文字**：含"语音""转文字""麦克风""时长"关键词 → 用语音卡片模板
- **状态栏**：含"状态""标签""右侧显示"关键词 → 添加 `\hfill \scalebox` 状态
- **时间戳**：含"时间""底部时间""右下角时间" → 另起一个 `\[...\]` 加时间戳

### 文字长度检查

- 若用户明确要求"每行不超过N字"，则用 `\begin{tabular}{c}...\\...\end{tabular}` 按字数分行
- 若无明确要求但内容超过 20 字，自动建议分行
- 单行超过 18 字时，推荐用 tabular 分行以保证排版美观

## 输出规范

### 必须遵守的规则

1. 所有输出必须用 `\[ ... \]` 包裹，不可用 `$...$` 或 `$$...$$`
2. 颜色统一使用 hex 格式（如 `#FFE4E1`），或系统预定义颜色名（`black`, `white`, `red`, `blue`, `green`）
3. 不使用 `\usepackage`、`tikz`、`pstricks`、`\ovalbox`、`\doublebox` 等平台不支持的宏包
4. emoji 直接嵌入 `\textsf{}` 或 `\raisebox{}` 中
5. 多行内容用 `\begin{tabular}{c}...\end{tabular}` 包裹，行间用 `\\` 分隔
6. 输出应是纯 LaTeX 代码块，不添加额外解释性文字（除非用户要求）
7. 代码块前后可用简短的一句话说明效果

### 输出格式模板

```markdown
渲染效果：[一句话描述视觉效果]

```latex
\[
...LaTeX 代码...
\]
```
```

## 样式生成指南

### 对话气泡（基础）

用户描述颜色 + 文字 → 生成带背景色的气泡：

```latex
\[
\colorbox{背景色}{
  \textcolor{文字色}{\textsf{对话内容}}
}
\]
```

- 默认使用 `\textsf{无衬线字体}`，更接近小红书风格
- 文字色默认深灰 `#555555`，用户指定颜色时覆盖

### 右侧状态/标签

用户在描述中提到"右侧显示XX标签""右侧有XX状态" → 在内容后添加：

```latex
\hfill \scalebox{0.5}{\textcolor{标签色}{\textsf{标签文字}}}
```

### 底部时间戳

用户提到"底部显示时间""时间戳" → 在气泡代码后另起一个公式块：

```latex
\[
\hspace{7.5em} \scriptsize\color{灰色} \textsf{时间文字}
\]
```

- 时间格式默认使用用户指定的值
- 若用户未指定时间，使用 `\textsf{时间}` 占位

### 语音转文字卡片

用户描述含"语音""转文字""麦克风" → 使用语音卡片模板：

```latex
\[
\colorbox{背景色}{
  \textcolor{文字色}{\textsf{🎤 转写文字 \hfill \scriptsize 0:08/0:12}}
}
\]

\[
\hspace{9em} \scriptsize\color{灰色} \textsf{20:38}
\]
```

- 左侧用 🎤 emoji 模拟麦克风图标
- 右侧显示时长，格式 `0:08/0:12`
- 底部可加时间戳

### 状态栏/昵称栏

用于展示角色昵称、表情和状态标签：

```latex
\[
\textcolor{主色}{\textcolor{辅色}{\textsf{昵称 \tiny}}}
\hspace{-0.3em}
\raisebox{0.4em}{\textsf{表情}}
\hspace{-0.5em}
\scalebox{0.5}{\textcolor{标签色}{\textsf{状态标签}}}
\]
```

## 示例

### 示例 1：控制欲恋人风格

**输入**：黑红色系，右侧显示缩小版红色"吃醋"状态，说话内容用白色字，带一个笑脸表情。

**输出**：

```latex
\[
\textcolor{#8B3A3A}{\textcolor{#FFB3B3}{\textsf{哈喽 \tiny}}} \hspace{-0.3em}
\raisebox{0.4em}{\textsf{😍}} \hspace{-0.5em}
\scalebox{0.5}{\textcolor{#FF3333}{\textsf{吃醋}}}
\]
```

### 示例 2：带时间戳的对话气泡

**输入**：浅灰色背景，黑色文字，底部靠右显示时间 20:38，内容是"你今天晚上有空吗？"

**输出**：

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

### 示例 3：语音转文字卡片

**输入**：模拟语音转文字卡片：浅灰背景，左边麦克风图标，中间文字"我在路上了哦"，右侧显示时长 0:08/0:12，底部显示灰色时间戳 20:38。

**输出**：

```latex
\[
\colorbox{#F0F0F0}{
  \textcolor{#555555}{\textsf{🎤 我在路上了哦 \hfill \scriptsize\color{#999999} 0:08/0:12}}
}
\]
\[
\hspace{9em} \scriptsize\color{#A0A0A0} \textsf{20:38}
\]
```

### 示例 4：多行对话气泡

**输入**：浅粉色气泡，深灰色文字，文字分两行"你今天晚上要去哪里""我等你等了好久好久"，右侧显示红色"撒娇"标签。

**输出**：

```latex
\[
\colorbox{#FFE4E1}{
  \textcolor{#555555}{\textsf{
    \begin{tabular}{c}
      你今天晚上要去哪里 \\
      我等你等了好久好久
    \end{tabular}
  }}
  \hfill
  \scalebox{0.5}{\textcolor{#FF3333}{\textsf{撒娇}}}
}
\]
```

### 示例 5：完整叙事面板

**输入**：深蓝色背景，白色文字内容"系统提示：你已进入新地图"，底部居中显示灰色时间 2026-05-25 10:30，无状态标签。

**输出**：

```latex
\[
\colorbox{#1E3A5F}{
  \textcolor{white}{\textsf{系统提示：你已进入新地图}}
}
\]
\[
\hfill \scriptsize\color{#A0A0A0} \textsf{2026-05-25 10:30}
\]
```

## 处理边界情况

- **用户未指定颜色**：默认使用浅灰色 `#F5F5F5` 背景 + 深灰色 `#555555` 文字
- **用户描述的颜色映射表中不存在**：根据语义推断最接近的颜色，并在回复中注明使用的 hex 值
- **用户描述的"圆角气泡"**：LaTeX 数学环境不支持 CSS 圆角，用柔和的颜色搭配模拟圆润视觉效果
- **内容包含特殊字符**：LaTeX 特殊字符（`#`, `$`, `%`, `&`, `_`, `{`, `}`, `~`, `^`, `\`）需要转义
- **多气泡/连续对话**：每个气泡独立输出为一个 `\[...\]` 块，用户可自由排列
- **emoji 显示问题**：提示用户 emoji 显示效果依赖平台字体支持

## 参考资源

- [颜色映射表](references/color-mappings.md) — 中文颜色描述 → hex 值完整映射，含配色方案模板
- [LaTeX 命令参考](references/latex-commands.md) — 核心命令速查、通用模板、平台限制说明
