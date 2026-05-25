# LaTeX 命令参考（增强版）

## fancybox 命令

| 命令 | 效果 | 示例 |
|------|------|------|
| `\colorbox{色}{内容}` | 纯色背景 | `\colorbox{#FFE4E1}{文字}` |
| `\fcolorbox{边框色}{底色}{内容}` | 带边框背景 | `\fcolorbox{red}{white}{文字}` |
| `\boxed{内容}` | 方框 | `\boxed{\text{标题}}` |
| `\shadowbox{内容}` | 阴影框 | `\shadowbox{\text{重要}}` |
| `\doublebox{内容}` | 双线框 | `\doublebox{\text{强调}}` |
| `\ovalbox{内容}` | 椭圆框 | `\ovalbox{\text{圆角}}` |
| `\Ovalbox{内容}` | 粗线椭圆框 | `\Ovalbox{\text{粗圆角}}` |

### 嵌套使用

```latex
% 椭圆框 + 彩色背景 + 状态标签
\ovalbox{
  \colorbox{bg}{
    \sffamily\color{txt}
    对话内容
    \hfill
    \scalebox{0.5}{\color{tag}\sffamily 标签}
  }
}
```

## TikZ 节点样式速查

### 基础节点

```latex
\node[
  fill=颜色,           % 填充色
  draw=颜色,           % 边框色
  line width=1pt,     % 边框宽度
  rounded corners=8pt,% 圆角半径
  text=颜色,           % 文字色
  font=\sffamily,     % 字体
  inner sep=12pt,     % 内边距
  text width=10cm,    % 文本宽度（自动换行）
  align=center,       % 文本对齐（left/center/right）
  minimum width=5cm,  % 最小宽度
  minimum height=2cm, % 最小高度
] (节点名) {内容};
```

### 阴影效果

```latex
% 基础阴影
drop shadow

% 自定义阴影
drop shadow={
  shadow xshift=2pt,       % 水平偏移
  shadow yshift=-2pt,      % 垂直偏移
  opacity=0.3,             % 透明度
  shadow blur radius=4pt,  % 模糊半径
  shadow scale=1.02,       % 缩放
  fill=black!50,           % 阴影颜色
}
```

### 渐变填充

```latex
% 从上到下渐变
\node[top color=red!80, bottom color=red!40] {...};

% 从左到右渐变
\node[left color=blue, right color=green] {...};

% 径向渐变
\node[inner color=white, outer color=red] {...};

% 自定义角度渐变
\node[shading=axis, shading angle=45,
      top color=red, bottom color=blue] {...};
```

### 特殊形状

```latex
% 圆角矩形（聊天气泡风格）
\node[fill=bg, rounded corners=12pt,
      inner sep=14pt, text width=8cm] {};

% 圆角矩形带尖角（对话气泡尾部）
\node[fill=bg, rounded corners=10pt,
      inner sep=12pt] (bubble) {};
\node[fill=bg, regular polygon, regular polygon sides=3,
      rotate=30, minimum size=8pt,
      below left=2pt of bubble.south west] {};

% 胶囊形（极圆角）
\node[fill=bg, rounded corners=20pt,
      inner sep=10pt] {};

% 色块标签
\node[fill=tag, rounded corners=3pt,
      text=white, font=\sffamily\tiny,
      inner sep=2pt] {标签};
```

## 定位参考

使用 `positioning` 库（`\usetikzlibrary{positioning}`）：

```latex
% 相对于其他节点定位
\node[above=5pt of A] {...};        % A 上方 5pt
\node[below left=3pt of A.south east] {...};  % A 右下角下方
\node[right=10pt of A.north east, anchor=north west] {...};

% 锚点：north, south, east, west, north east, south west 等
% 组合：A.north east, B.south west
```

## 常用尺寸参考

| 元素 | 推荐值 |
|------|--------|
| 气泡圆角 | `rounded corners=8pt~14pt` |
| 标签圆角 | `rounded corners=2pt~4pt` |
| 气泡内边距 | `inner sep=10pt~16pt` |
| 气泡文本宽度 | `text width=8cm~12cm` |
| 阴影模糊 | `shadow blur radius=2pt~6pt` |
| 阴影偏移 | `xshift=1~3pt, yshift=-1~-3pt` |
| 阴影透明度 | `opacity=0.15~0.4` |
| 标签文字大小 | `\tiny` 或 `\fontsize{8}{10}\selectfont` |
| 时间戳文字大小 | `\scriptsize` |
| 节点间距 | `2pt~6pt` |

## 文本样式混合

```latex
% 一个节点内混合多种样式
\node[fill=bg, rounded corners=10pt, inner sep=10pt] {
  \sffamily
  {\large\bfseries 标题} \\[4pt]
  {\small\color{gray} 副标题} \\[8pt]
  正文内容文字
};
```
