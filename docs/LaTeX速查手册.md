# LaTeX 速查手册

## 1. 文档结构

```latex
\documentclass[12pt, a4paper]{article}  % 文档类型: article, report, book, beamer
\usepackage[utf8]{inputenc}             % 编码
\usepackage[T1]{fontenc}                % 字体编码
\usepackage{ctex}                       % 中文支持

\title{标题}
\author{作者}
\date{\today}

\begin{document}
\maketitle          % 生成标题
\tableofcontents    % 生成目录
\newpage

% 正文内容

\end{document}
```

### 常用文档类选项

| 选项 | 说明 |
|------|------|
| `10pt/11pt/12pt` | 字体大小 |
| `a4paper/letterpaper` | 纸张大小 |
| `twocolumn` | 双栏排版 |
| `landscape` | 横向页面 |
| `draft` | 草稿模式（不渲染图片） |

---

## 2. 常用宏包

```latex
\usepackage{amsmath}      % 数学公式增强
\usepackage{amssymb}      % 数学符号
\usepackage{graphicx}     % 插入图片
\usepackage{hyperref}     % 超链接
\usepackage{geometry}     % 页面布局
\usepackage{listings}     % 代码高亮
\usepackage{xcolor}       % 颜色支持
\usepackage{booktabs}     % 美化表格
\usepackage{enumitem}     % 列表定制
\usepackage{fancyhdr}     % 页眉页脚
\usepackage{caption}      % 图表标题定制
\usepackage{subcaption}   % 子图
\usepackage{float}        % 浮动体控制
\usepackage{tikz}         % 绘图
\usepackage{biblatex}     % 参考文献
```

---

## 3. 章节层级

```latex
\part{部分}              % 仅 book/report
\chapter{章}             % 仅 book/report
\section{节}
\subsection{小节}
\subsubsection{小小节}
\paragraph{段}
\subparagraph{子段}
```

带星号 `\section*{标题}` 不编号、不进入目录。

---

## 4. 文本格式

```latex
\textbf{粗体}       \textit{斜体}       \underline{下划线}
\texttt{等宽}       \textsc{小型大写}    \emph{强调}
\textrm{衬线}       \textsf{无衬线}

{\tiny 极小} {\small 小} {\normalsize 正常} {\large 大} {\Large 更大} {\LARGE 很大} {\huge 巨大} {\Huge 最大}
```

---

## 5. 列表

```latex
% 无序列表
\begin{itemize}
  \item 项目一
  \item 项目二
\end{itemize}

% 有序列表
\begin{enumerate}
  \item 第一
  \item 第二
\end{enumerate}

% 描述列表
\begin{description}
  \item[术语] 解释内容
\end{description}
```

---

## 6. 数学公式

### 行内与行间

```latex
行内公式：$E = mc^2$

行间公式（无编号）：
\[ a^2 + b^2 = c^2 \]

行间公式（有编号）：
\begin{equation}
  F = ma
\end{equation}
```

### 常用数学符号

| 类别 | 代码 | 效果 |
|------|------|------|
| 分数 | `\frac{a}{b}` | a/b |
| 根号 | `\sqrt{x}`, `\sqrt[3]{x}` | √x, ³√x |
| 上下标 | `x^{2}`, `x_{i}` | x², xᵢ |
| 求和 | `\sum_{i=1}^{n}` | Σ |
| 积分 | `\int_{a}^{b}` | ∫ |
| 极限 | `\lim_{x \to 0}` | lim |
| 偏导 | `\partial` | ∂ |
| 无穷 | `\infty` | ∞ |
| 属于 | `\in`, `\notin` | ∈, ∉ |
| 子集 | `\subset`, `\subseteq` | ⊂, ⊆ |
| 箭头 | `\to`, `\Rightarrow`, `\iff` | →, ⇒, ⇔ |
| 点乘 | `\cdot`, `\times`, `\div` | ·, ×, ÷ |
| 不等 | `\leq`, `\geq`, `\neq`, `\approx` | ≤, ≥, ≠, ≈ |
| 希腊 | `\alpha \beta \gamma \delta \epsilon \theta \lambda \mu \pi \sigma \omega` | α β γ δ ε θ λ μ π σ ω |
| 大写希腊 | `\Gamma \Delta \Theta \Lambda \Pi \Sigma \Omega` | Γ Δ Θ Λ Π Σ Ω |

### 多行公式

```latex
% 对齐（以 & 对齐，\\ 换行）
\begin{align}
  f(x) &= x^2 + 2x + 1 \\
       &= (x+1)^2
\end{align}

% 分段函数
\begin{equation}
  f(x) = \begin{cases}
    x^2  & x \geq 0 \\
    -x   & x < 0
  \end{cases}
\end{equation}

% 矩阵
\begin{equation}
  A = \begin{pmatrix}    % pmatrix圆括号, bmatrix方括号, vmatrix竖线
    1 & 2 \\
    3 & 4
  \end{pmatrix}
\end{equation}
```

### 数学环境中常用命令

```latex
\hat{a}  \bar{a}  \vec{a}  \dot{a}  \ddot{a}  \tilde{a}
\overbrace{abc}^{n}    \underbrace{abc}_{n}
\overline{abc}         \underline{abc}
\text{公式中插入文字}
\left( \frac{a}{b} \right)   % 自适应括号大小
```

---

## 7. 图片

```latex
\usepackage{graphicx}

\begin{figure}[htbp]   % h当前 t页顶 b页底 p独立页
  \centering
  \includegraphics[width=0.8\textwidth]{image.png}
  \caption{图片标题}
  \label{fig:example}
\end{figure}

引用：如图~\ref{fig:example} 所示。
```

---

## 8. 表格

```latex
\begin{table}[htbp]
  \centering
  \caption{表格标题}
  \label{tab:example}
  \begin{tabular}{lcr}   % l左对齐 c居中 r右对齐 | 竖线
    \toprule
    列1 & 列2 & 列3 \\
    \midrule
    A   & B   & C   \\
    D   & E   & F   \\
    \bottomrule
  \end{tabular}
\end{table}
```

合并单元格：

```latex
\multicolumn{3}{c}{合并3列}       % 跨列
\usepackage{multirow}
\multirow{2}{*}{合并2行}          % 跨行
```

---

## 9. 代码插入

```latex
\usepackage{listings}

\lstset{
  language=Python,
  basicstyle=\ttfamily\small,
  keywordstyle=\color{blue},
  commentstyle=\color{gray},
  numbers=left,
  frame=single,
  breaklines=true
}

\begin{lstlisting}
def hello():
    print("Hello, LaTeX!")
\end{lstlisting}

行内代码：\lstinline|print("hi")|
```

---

## 10. 页面布局

```latex
\usepackage{geometry}
\geometry{
  top=2.5cm,
  bottom=2.5cm,
  left=3cm,
  right=3cm
}

% 页眉页脚
\usepackage{fancyhdr}
\pagestyle{fancy}
\fancyhf{}                        % 清空默认
\fancyhead[L]{左页眉}
\fancyhead[R]{右页眉}
\fancyfoot[C]{\thepage}           % 页码居中
```

---

## 11. 引用与参考文献

```latex
% 交叉引用
\label{sec:intro}
如第~\ref{sec:intro} 节，第~\pageref{sec:intro} 页。

% 参考文献（BibLaTeX）
\usepackage[backend=biber, style=numeric]{biblatex}
\addbibresource{refs.bib}

正文引用：\cite{key2024}
文末输出：\printbibliography
```

`.bib` 文件格式：

```bibtex
@article{key2024,
  author  = {张三 and 李四},
  title   = {论文标题},
  journal = {期刊名},
  year    = {2024},
  volume  = {1},
  pages   = {1--10}
}
```

---

## 12. 超链接

```latex
\usepackage{hyperref}
\hypersetup{colorlinks=true, linkcolor=blue, urlcolor=cyan, citecolor=green}

\href{https://www.example.com}{显示文字}
\url{https://www.example.com}
```

---

## 13. 自定义命令与环境

```latex
% 新命令
\newcommand{\R}{\mathbb{R}}              % 无参数
\newcommand{\norm}[1]{\left\| #1 \right\|}  % 1个参数

% 新环境
\newenvironment{mybox}{%
  \begin{center}\begin{tabular}{|p{0.9\textwidth}|}
  \hline
}{%
  \\\hline\end{tabular}\end{center}
}
```

---

## 14. 特殊字符与空格

### 转义字符

```latex
\%  \$  \&  \#  \_  \{  \}  \~{}  \^{}  \textbackslash
```

### 空格控制

```latex
\quad       % 1em 空格
\qquad      % 2em 空格
\,          % 窄空格 (3/18 em)
\;          % 中空格 (4/18 em)
\:          % (5/18 em)
\!          % 负窄空格
~           % 不可断行空格（用于 图~\ref{} 等）
\hspace{2cm}   % 水平空格
\vspace{1cm}   % 垂直空格
\\[5pt]        % 换行并加额外垂直间距
\newpage       % 强制换页
```

---

## 15. 浮动体与位置控制

```latex
\begin{figure}[H]     % 需要 float 宏包，强制当前位置
\begin{figure}[!htbp] % ! 忽略部分限制

% 文字环绕
\usepackage{wrapfig}
\begin{wrapfigure}{r}{0.4\textwidth}
  \includegraphics[width=0.38\textwidth]{img.png}
\end{wrapfigure}
```

---

## 16. 脚注与边注

```latex
这是正文\footnote{这是脚注内容}。
\marginpar{边注内容}
```

---

## 17. 定理环境

```latex
\usepackage{amsthm}
\newtheorem{theorem}{定理}[section]
\newtheorem{lemma}[theorem]{引理}
\newtheorem{definition}{定义}

\begin{theorem}
  定理内容。
\end{theorem}
\begin{proof}
  证明过程。
\end{proof}
```

---

## 18. TikZ 绘图基础

```latex
\usepackage{tikz}

\begin{tikzpicture}
  \draw (0,0) -- (2,0) -- (2,2) -- cycle;         % 三角形
  \draw[thick, ->] (0,0) -- (3,0) node[right]{$x$}; % 带箭头
  \draw[red, dashed] (0,0) circle (1);              % 虚线圆
  \fill[blue!30] (0,0) rectangle (1,1);             % 填充矩形
  \node at (1,1) {文字};                            % 文字节点
\end{tikzpicture}
```

---

## 19. 编译命令

```bash
# 普通编译
pdflatex main.tex

# 中文文档
xelatex main.tex

# 含参考文献（完整流程）
xelatex main.tex
biber main
xelatex main.tex
xelatex main.tex

# latexmk 自动化（推荐）
latexmk -xelatex main.tex
latexmk -c          # 清理辅助文件
```

---

## 20. 常见问题速查

| 问题 | 解决方案 |
|------|----------|
| 中文不显示 | 用 `xelatex` 编译 + `\usepackage{ctex}` |
| 图片找不到 | 检查路径，或加 `\graphicspath{{./images/}}` |
| 表格太宽 | 用 `tabularx` 或 `\resizebox{\textwidth}{!}{...}` |
| 公式编号不对 | 检查 `equation` 与 `equation*` 的使用 |
| 目录不更新 | 编译两次 |
| 参考文献不显示 | 运行 `biber` 后再编译两次 |
| 浮动体乱跑 | 加 `[H]` 选项（需 `float` 宏包） |
| 字体缺失 | 安装对应字体或换用系统已有字体 |
