# 绵阳师范学院本科毕业论文 LaTeX 模板（2026修订版 v3）

## 完整模板代码1

```latex
% ============================================================
% 绵阳师范学院理工科本科毕业设计（论文）LaTeX 模板
% 依据《格式规范（2026修订版）》编制
% 编译方式：xelatex -> bibtex -> xelatex -> xelatex
% ============================================================

\documentclass[UTF8, 12pt, a4paper, openany]{article}

% ======================== 宏包加载 ========================
\usepackage{ctex}
\usepackage{array}
\usepackage{newtxtext, newtxmath}
\usepackage[final]{pdfpages}
\usepackage{graphicx}
\graphicspath{{figures/}}
\DeclareGraphicsExtensions{.pdf,.png,.jpg,.jpeg}
\usepackage{caption}
\usepackage{geometry}
\usepackage{titlesec}
\usepackage{titletoc}
\usepackage{amsmath, amssymb}
\usepackage{fancyhdr}
\usepackage{booktabs}
\usepackage{hyperref}
\usepackage[numbers, sort&compress, super]{natbib}
\usepackage{enumerate}
\usepackage{float}

% ======================== 页面布局 ========================
% 上3cm 下2.5cm 左2.5cm 右2.5cm 页眉1.5cm 页脚1.5cm
\geometry{
  a4paper,
  top=3cm,
  bottom=2.5cm,
  left=2.5cm,
  right=2.5cm,
  headheight=14pt,
  headsep=1cm,
  footskip=1cm
}

% ======================== 段落设置 ========================
% 首行缩进2字符，小四号宋体，多倍行距1.25，段前段后0
\setlength{\parindent}{2em}
\linespread{1.25}
\setlength{\parskip}{0pt}

% ======================== 页眉页脚 ========================
% 页眉：宋体五号居中；页码：页脚居中 Times New Roman 小五号
\pagestyle{fancy}
\fancyhf{}
\chead{\zihao{5}\songti 绵阳师范学院202X届本科毕业论文（设计）}
\cfoot{\zihao{-5}\rmfamily \thepage}
\renewcommand{\headrulewidth}{0.4pt}

\fancypagestyle{plain}{
  \fancyhf{}
  \cfoot{\zihao{-5}\rmfamily \thepage}
  \renewcommand{\headrulewidth}{0pt}
}
\fancypagestyle{empty}{
  \fancyhf{}
  \renewcommand{\headrulewidth}{0pt}
  \renewcommand{\footrulewidth}{0pt}
}

% ======================== 章节标题格式 ========================
% 一级标题：居中，黑体三号，1.5倍行距，段前0磅、段后12磅
\titleformat{\section}{\centering\linespread{1.5}\selectfont\zihao{3}\heiti}{\thesection}{1em}{}
\titlespacing{\section}{0pt}{0pt}{12bp}

% 二级标题：居左无缩进，黑体四号，1.5倍行距，段前段后0行
\titleformat{\subsection}{\linespread{1.5}\selectfont\zihao{4}\heiti}{\thesubsection}{1em}{}
\titlespacing{\subsection}{0pt}{0pt}{0pt}

% 三级标题：居左无缩进，黑体小四号，1.5倍行距，段前段后0行
\titleformat{\subsubsection}{\linespread{1.5}\selectfont\zihao{-4}\heiti}{\thesubsubsection}{1em}{}
\titlespacing{\subsubsection}{0pt}{0pt}{0pt}

% 每章另起一页
\newcommand{\sectionbreak}{\clearpage}

% ======================== 目录设置 ========================
% "目 录"居中，宋体小二号加粗，段后12磅
% 正文宋体小四号，1.25倍行距，展示三级标题
\renewcommand{\contentsname}{%
  \centerline{\zihao{-2}\songti\textbf{目\quad 录}}\vspace{12bp}%
}

\titlecontents{section}[0pt]
{\zihao{-4}\songti \vspace{2pt}}
{\contentspush{\thecontentslabel\hspace{1em}}}
{}
{\titlerule*[0.3pc]{.}\contentspage}

\titlecontents{subsection}[2em]
{\zihao{-4}\songti \vspace{2pt}}
{\contentspush{\thecontentslabel\hspace{1em}}}
{}
{\titlerule*[0.3pc]{.}\contentspage}

\titlecontents{subsubsection}[4em]
{\zihao{-4}\songti \vspace{2pt}}
{\contentspush{\thecontentslabel\hspace{1em}}}
{}
{\titlerule*[0.3pc]{.}\contentspage}

% ======================== 图表标题设置 ========================
% 规范要求：黑体五号，分章编号
% 定义黑体标签字体（"图""表"二字为黑体）
\DeclareCaptionFont{heiticaption}{\zihao{5}\heiti}

% 图：图名位于图下方居中，黑体五号，编号格式 图 X-Y
\renewcommand{\thefigure}{\thesection-\arabic{figure}}
\makeatletter\@addtoreset{figure}{section}\makeatother
\captionsetup[figure]{
  font=heiticaption,
  labelfont=heiticaption,
  labelsep=space,
  format=hang,
  justification=centering
}
\renewcommand{\figurename}{图}

% 表：表名在表格上方居中，黑体五号，编号格式 表 X-Y
\renewcommand{\thetable}{\thesection-\arabic{table}}
\makeatletter\@addtoreset{table}{section}\makeatother
\captionsetup[table]{
  font=heiticaption,
  labelfont=heiticaption,
  labelsep=space,
  format=hang,
  justification=centering
}
\renewcommand{\tablename}{表}

% ======================== 公式编号 ========================
% 分章编号，格式 (X-Y)
\renewcommand{\theequation}{\thesection-\arabic{equation}}
\makeatletter\@addtoreset{equation}{section}\makeatother

% ======================== 参考文献设置 ========================
% 顺序编码制，natbib super 选项使 \cite 自动产生上标 [序号]
\renewcommand\refname{\centerline{\zihao{3}\heiti 参考文献}}

% ======================== 超链接设置 ========================
\hypersetup{
  colorlinks=true,
  linkcolor=black,
  citecolor=black,
  urlcolor=black
}

% ======================== 文档开始 ========================
\begin{document}

% ==================== 封面 ====================
% 封面不加页眉，不编页码
\thispagestyle{empty}

\begin{titlepage}
\begin{center}

\vspace*{2cm}

% 校名图片（替换为学校校徽/校名图片）
% \includegraphics[width=10cm]{校名图片文件名}

\vspace{1.5cm}

{\zihao{1}\heiti 202X届本科毕业论文（设计）}

\vspace{3cm}

% 题目（黑体三号，数字外文 Times New Roman 三号）
\begin{tabular}{>{\zihao{3}\heiti}r >{\centering\arraybackslash\zihao{3}\heiti}p{10cm}}
题\quad 目 & 论文中文题目 \\[12pt]
\end{tabular}

\vspace{2cm}

% 信息栏（黑体三号）
\begin{tabular}{>{\zihao{3}\heiti}r >{\centering\arraybackslash\zihao{3}\heiti}p{8cm}}
学\quad\quad 院 & XX学院 \\[10pt]
专\quad\quad 业 & XX专业 \\[10pt]
学生姓名 & 张三 \\[10pt]
学\quad\quad 号 & 20XXXXXXXXXX \\[10pt]
指导教师 & 李四\quad 教授 \\[10pt]
\end{tabular}

\vspace{2cm}

{\zihao{3}\heiti 论文工作时间：202X年12月——202X年5月}

\end{center}
\end{titlepage}

% ==================== 原创性声明 ====================
% 标题：黑体小二号居中，1.5倍行距，段后12磅
% 正文：宋体四号，1.25倍行距
\thispagestyle{empty}
\begin{center}
{\linespread{1.5}\selectfont\zihao{-2}\heiti 原创性声明\par}
\end{center}

\vspace{12bp}

{\zihao{4}\songti
\setlength{\parindent}{2em}

本人郑重声明：所呈交的学位论文（设计）是本人在指导教师的指导下，按照学校有关规定，独立研究完成的。本人在毕业论文（设计）写作过程中恪守学术道德和学术规范，论文中凡引用他人已经发表或未发表的成果、数据、观点等，均已明确注明并详细列出有关文献的名称、作者、年份、刊物名称和出版文献的出版机构、出版地和版次等内容，除此均为本人观点。论文（设计）中不存在抄袭、剽窃他人学术成果和伪造篡改他人实验数据的情况。如有违规行为，我愿承担一切责任并接受学校处理。
}

\vspace{2\baselineskip}

{\zihao{4}\songti 论文作者签名：\underline{\hspace{5cm}}\quad 日\quad 期：\underline{\hspace{5cm}}}

% ==================== 使用授权声明 ====================
\newpage
\thispagestyle{empty}
\begin{center}
{\linespread{1.5}\selectfont\zihao{-2}\heiti 关于使用授权的声明\par}
\end{center}

\vspace{12bp}

{\zihao{4}\songti
\setlength{\parindent}{2em}

本人在指导老师指导下所完成的毕业论文（设计）及相关的资料（包括图纸、试验记录、原始数据、实物照片、图片、录音带、设计手稿等），知识产权归属绵阳师范学院。本人完全了解绵阳师范学院有关保存、使用毕业论文（设计）的规定，本人授权绵阳师范学院可以将本毕业论文（设计）的全部或部分内容编入有关数据库进行检索，可以采用任何复制手段保存和汇编本毕业论文（设计）。如果发表相关成果，一定征得指导教师同意，且第一署名单位为绵阳师范学院。本人离校后使用毕业论文（设计）或与该论文直接相关的学术论文或成果时，第一署名单位仍然为绵阳师范学院。

本毕业论文（设计）内容不涉及国家秘密、商业秘密及其他需要保密的内容，适用于上述授权。
}

\vspace{2\baselineskip}

{\zihao{4}\songti 论文作者签名：\underline{\hspace{5cm}}\quad 日\quad 期：\underline{\hspace{5cm}}}

\vspace{1\baselineskip}

{\zihao{4}\songti 指导教师签名：\underline{\hspace{5cm}}\quad 日\quad 期：\underline{\hspace{5cm}}}

% ==================== 中文摘要 ====================
\newpage
\setcounter{page}{1}
\pagenumbering{Roman}
\thispagestyle{fancy}

% 题目页标题：黑体小二号居中，段后12磅
\begin{center}
{\zihao{-2}\heiti 本科毕业设计（论文）题目}
\end{center}

\vspace{12bp}

% 学生/教师行：首行缩进14字符，楷体小四号，单倍行距，段后6磅
{\zihao{-4}\kaishu
\hspace{14\ccwd}学\quad\quad 生：张三\par\vspace{6bp}
\hspace{14\ccwd}指导教师：李四\par\vspace{6bp}
}

\vspace{1\baselineskip}

% 摘要：居左不缩进，黑体小四号；正文宋体小四号，1.25倍行距
\noindent{\zihao{-4}\heiti 摘要}：{\zihao{-4}\songti 摘要内容。摘要是对论文内容不加注释和评论的简短陈述，要求扼要说明研究工作的目的、主要材料和方法、研究结果、结论、科学意义或应用价值等，是一篇具有独立性和完整性的短文。篇幅控制在1页以内，约400字。}

% 关键词：段前1行，黑体小四号；词条宋体小四号，中文分号间隔
\vspace{1\baselineskip}

\noindent{\zihao{-4}\heiti 关键词}：{\zihao{-4}\songti 关键词一；关键词二；关键词三；关键词四；关键词五}

% ==================== 英文摘要 ====================
\newpage
\thispagestyle{fancy}

% 英文标题：Times New Roman 加粗小二号居中，段后12磅
\begin{center}
{\zihao{-2}\bfseries The Subject of Graduation Design (Thesis) of MNU}
\end{center}

\vspace{12bp}

% Undergraduate/Supervisor：TNR 小四号，首行缩进14字符，段后6磅
{\zihao{-4}\rmfamily
\hspace{14\ccwd}Undergraduate: San Zhang\par\vspace{6bp}
\hspace{14\ccwd}Supervisor: Si Li\par\vspace{6bp}
}

\vspace{1\baselineskip}

% Abstract：TNR 加粗小四号居左；正文 TNR 小四号
\noindent{\zihao{-4}\bfseries Abstract}: {\zihao{-4} English abstract content goes here. The abstract should correspond to the Chinese abstract and be written in third person, present tense.}

% Key words：段前1行，TNR 加粗小四号；词条 TNR 小四号，英文分号分隔
\vspace{1\baselineskip}

\noindent{\zihao{-4}\bfseries Key words}: {\zihao{-4} keyword one; keyword two; keyword three; keyword four; keyword five}

% ==================== 目录 ====================
\newpage
\thispagestyle{fancy}
\tableofcontents
\newpage

% ==================== 正文 ====================
\setcounter{page}{1}
\pagenumbering{arabic}

\section{绪\quad 论}

绪论应综合评述前人工作，说明论文撰写目的、国内外研究现状、现实意义，提出中心论点。

\subsection{国内研究现状}

正文内容……

\subsection{国外研究现状}

正文内容……

\section{正文章节标题}

正文内容示例。正文统一首行缩进2字符，宋体小四号，多倍行距1.25。

\subsection{二级标题示例}

正文内容……

\subsubsection{三级标题示例}

正文内容……

% ---- 图片示例 ----
% 图居中，图与上方正文空一行，图名在图下方居中，黑体五号

\begin{figure}[htbp]
  \centering
  % \includegraphics[width=0.7\textwidth]{示例图片}
  \caption{图片标题示例}
  \label{fig:example}
\end{figure}

如图~\ref{fig:example} 所示……

% ---- 表格示例 ----
% 三线表，表名在表格上方居中，黑体五号

\begin{table}[htbp]
  \centering
  \caption{表格标题示例}
  \label{tab:example}
  \begin{tabular}{ccc}
    \toprule
    列1 & 列2 & 列3 \\
    \midrule
    数据A & 数据B & 数据C \\
    数据D & 数据E & 数据F \\
    \bottomrule
  \end{tabular}
\end{table}

如表~\ref{tab:example} 所示……

% ---- 公式示例 ----
% 公式居中，编号居右，分章编号

\begin{equation}
  E = mc^2
  \label{eq:example}
\end{equation}

如式~(\ref{eq:example}) 所示……

% ---- 引用示例 ----
% \cite 自动产生上标 [序号]
正文中引用参考文献示例\cite{ref1}。

% ==================== 结论 ====================
% 结论无编号，手动加入目录
\newpage
\addcontentsline{toc}{section}{结\quad 论}
\section*{结\quad 论}

结论是全文总结与归纳，基于理论分析、实验数据得出总观点，要求完整、准确、鲜明，突出研究创新点与新见解。

% ==================== 参考文献 ====================
\newpage
\addcontentsline{toc}{section}{参考文献}

\begin{thebibliography}{99}
\zihao{5}\setlength{\itemsep}{0pt}\setlength{\parsep}{0pt}

\bibitem{ref1} 陈登原. 国史旧闻：第1卷[M]. 北京：中华书局，2000: 29.
\bibitem{ref2} 袁训来，陈哲，肖书海，等. 蓝田生物群[J]. 科学通报，2012, 55(34): 3219.
\bibitem{ref3} 贾东琴，柯平. 面向数字素养的高校图书馆数字服务体系研究[C]// 中国图书馆学会年会论文集: 2011年卷. 北京：国家图书馆出版社，2011: 45-52.

\end{thebibliography}

% ==================== 致谢 ====================
\newpage
\addcontentsline{toc}{section}{致\quad 谢}

% 致谢标题：黑体小三号居中，段后12磅
\begin{center}
{\zihao{-3}\heiti 致\quad 谢}
\end{center}
\vspace{12bp}

本论文的完成，离不开指导教师的悉心指导、同窗好友的帮助以及学校提供的学习平台。在此，向所有给予我帮助和支持的师长、同学、家人致以诚挚的谢意。

% ==================== 附录 ====================
\newpage
\addcontentsline{toc}{section}{附录A\quad 附录名称}

% 附录标题：黑体三号居中，段后12磅
\begin{center}
{\zihao{3}\heiti 附录A\quad 附录名称}
\end{center}
\vspace{12bp}

附录内容。附录可放置冗长公式推导、原始数据、程序代码、调研材料、符号说明等辅助内容。

\end{document}
```

---

## Vscode+TeXLive不报错（修改后）

```latex
% !TEX program = xelatex
% ============================================================
% 绵阳师范学院理工科本科毕业设计（论文）LaTeX 模板
% 依据《格式规范（2026修订版）》编制
% 编译方式：xelatex -> bibtex -> xelatex -> xelatex
% ============================================================

\documentclass[UTF8, 12pt, a4paper]{article}

% ======================== 宏包加载 ========================
\usepackage{ctex}
\usepackage{array}
\usepackage{newtxmath}
\setmainfont{Times New Roman}
\usepackage[final]{pdfpages}
\usepackage{graphicx}
\graphicspath{{figures/}}
\DeclareGraphicsExtensions{.pdf,.png,.jpg,.jpeg}
\usepackage{caption}
\usepackage{geometry}
\usepackage{titlesec}
\usepackage{titletoc}
\usepackage{amsmath}
\let\Bbbk\relax
\usepackage{amssymb}
\usepackage{fancyhdr}
\usepackage{booktabs}
\usepackage{hyperref}
\usepackage[numbers, sort&compress, super]{natbib}
\usepackage{enumerate}
\usepackage{float}

% ======================== 页面布局 ========================
% 上3cm 下2.5cm 左2.5cm 右2.5cm 页眉1.5cm 页脚1.5cm
\geometry{
  a4paper,
  top=3cm,
  bottom=2.5cm,
  left=2.5cm,
  right=2.5cm,
  headheight=14pt,
  headsep=1cm,
  footskip=1cm
}

% ======================== 段落设置 ========================
% 首行缩进2字符，小四号宋体，多倍行距1.25，段前段后0
\setlength{\parindent}{2em}
\linespread{1.25}
\setlength{\parskip}{0pt}

% ======================== 页眉页脚 ========================
% 页眉：宋体五号居中；页码：页脚居中 Times New Roman 小五号
\pagestyle{fancy}
\fancyhf{}
\chead{\zihao{5}\songti 绵阳师范学院202X届本科毕业论文（设计）}
\cfoot{\zihao{-5}\rmfamily \thepage}
\renewcommand{\headrulewidth}{0.4pt}

\fancypagestyle{plain}{
  \fancyhf{}
  \cfoot{\zihao{-5}\rmfamily \thepage}
  \renewcommand{\headrulewidth}{0pt}
}
\fancypagestyle{empty}{
  \fancyhf{}
  \renewcommand{\headrulewidth}{0pt}
  \renewcommand{\footrulewidth}{0pt}
}

% ======================== 章节标题格式 ========================
% 一级标题：居中，黑体三号，1.5倍行距，段前0磅、段后12磅
\titleformat{\section}{\centering\linespread{1.5}\selectfont\zihao{3}\heiti}{\thesection}{1em}{}
\titlespacing{\section}{0pt}{0pt}{12bp}

% 二级标题：居左无缩进，黑体四号，1.5倍行距，段前段后0行
\titleformat{\subsection}{\linespread{1.5}\selectfont\zihao{4}\heiti}{\thesubsection}{1em}{}
\titlespacing{\subsection}{0pt}{0pt}{0pt}

% 三级标题：居左无缩进，黑体小四号，1.5倍行距，段前段后0行
\titleformat{\subsubsection}{\linespread{1.5}\selectfont\zihao{-4}\heiti}{\thesubsubsection}{1em}{}
\titlespacing{\subsubsection}{0pt}{0pt}{0pt}

% 每章另起一页
\newcommand{\sectionbreak}{\clearpage}

% ======================== 目录设置 ========================
% "目 录"居中，宋体小二号加粗，段后12磅
% 正文宋体小四号，1.25倍行距，展示三级标题
\renewcommand{\contentsname}{%
  \centerline{\zihao{-2}\songti\textbf{目\quad 录}}\vspace{12bp}%
}

\titlecontents{section}[0pt]
{\zihao{-4}\songti \vspace{2pt}}
{\contentspush{\thecontentslabel\hspace{1em}}}
{}
{\titlerule*[0.3pc]{.}\contentspage}

\titlecontents{subsection}[2em]
{\zihao{-4}\songti \vspace{2pt}}
{\contentspush{\thecontentslabel\hspace{1em}}}
{}
{\titlerule*[0.3pc]{.}\contentspage}

\titlecontents{subsubsection}[4em]
{\zihao{-4}\songti \vspace{2pt}}
{\contentspush{\thecontentslabel\hspace{1em}}}
{}
{\titlerule*[0.3pc]{.}\contentspage}

% ======================== 图表标题设置 ========================
% 规范要求：黑体五号，分章编号
% 定义黑体标签字体（"图""表"二字为黑体）
\DeclareCaptionFont{heiticaption}{\zihao{5}\heiti}

% 图：图名位于图下方居中，黑体五号，编号格式 图 X-Y
\renewcommand{\thefigure}{\thesection-\arabic{figure}}
\makeatletter\@addtoreset{figure}{section}\makeatother
\captionsetup[figure]{
  font=heiticaption,
  labelfont=heiticaption,
  labelsep=space,
  format=hang,
  justification=centering
}
\renewcommand{\figurename}{图}

% 表：表名在表格上方居中，黑体五号，编号格式 表 X-Y
\renewcommand{\thetable}{\thesection-\arabic{table}}
\makeatletter\@addtoreset{table}{section}\makeatother
\captionsetup[table]{
  font=heiticaption,
  labelfont=heiticaption,
  labelsep=space,
  format=hang,
  justification=centering
}
\renewcommand{\tablename}{表}

% ======================== 公式编号 ========================
% 分章编号，格式 (X-Y)
\renewcommand{\theequation}{\thesection-\arabic{equation}}
\makeatletter\@addtoreset{equation}{section}\makeatother

% ======================== 参考文献设置 ========================
% 顺序编码制，natbib super 选项使 \cite 自动产生上标 [序号]
\renewcommand\refname{\centerline{\zihao{3}\heiti 参考文献}}

% ======================== 超链接设置 ========================
\hypersetup{
  colorlinks=true,
  linkcolor=black,
  citecolor=black,
  urlcolor=black
}

% ======================== 文档开始 ========================
\begin{document}

% ==================== 封面 ====================
% 封面不加页眉，不编页码
\thispagestyle{empty}

\begin{titlepage}
\begin{center}

\vspace*{2cm}

% 校名图片（替换为学校校徽/校名图片）
% \includegraphics[width=10cm]{校名图片文件名}

\vspace{1.5cm}

{\zihao{1}\heiti 202X届本科毕业论文（设计）}

\vspace{3cm}

% 题目（黑体三号，数字外文 Times New Roman 三号）
\begin{tabular}{>{\zihao{3}\heiti}r >{\centering\arraybackslash\zihao{3}\heiti}p{10cm}}
题\quad 目 & 论文中文题目 \\[12pt]
\end{tabular}

\vspace{2cm}

% 信息栏（黑体三号）
\begin{tabular}{>{\zihao{3}\heiti}r >{\centering\arraybackslash\zihao{3}\heiti}p{8cm}}
学\quad\quad 院 & XX学院 \\[10pt]
专\quad\quad 业 & XX专业 \\[10pt]
学生姓名 & 张三 \\[10pt]
学\quad\quad 号 & 20XXXXXXXXXX \\[10pt]
指导教师 & 李四\quad 教授 \\[10pt]
\end{tabular}

\vspace{2cm}

{\zihao{3}\heiti 论文工作时间：202X年12月——202X年5月}

\end{center}
\end{titlepage}

% ==================== 原创性声明 ====================
% 标题：黑体小二号居中，1.5倍行距，段后12磅
% 正文：宋体四号，1.25倍行距
\thispagestyle{empty}
\begin{center}
{\linespread{1.5}\selectfont\zihao{-2}\heiti 原创性声明\par}
\end{center}

\vspace{12bp}

{\zihao{4}\songti
\setlength{\parindent}{2em}

本人郑重声明：所呈交的学位论文（设计）是本人在指导教师的指导下，按照学校有关规定，独立研究完成的。本人在毕业论文（设计）写作过程中恪守学术道德和学术规范，论文中凡引用他人已经发表或未发表的成果、数据、观点等，均已明确注明并详细列出有关文献的名称、作者、年份、刊物名称和出版文献的出版机构、出版地和版次等内容，除此均为本人观点。论文（设计）中不存在抄袭、剽窃他人学术成果和伪造篡改他人实验数据的情况。如有违规行为，我愿承担一切责任并接受学校处理。
}

\vspace{2\baselineskip}

{\zihao{4}\songti 论文作者签名：\underline{\hspace{5cm}}\quad 日\quad 期：\underline{\hspace{5cm}}}

% ==================== 使用授权声明 ====================
\newpage
\thispagestyle{empty}
\begin{center}
{\linespread{1.5}\selectfont\zihao{-2}\heiti 关于使用授权的声明\par}
\end{center}

\vspace{12bp}

{\zihao{4}\songti
\setlength{\parindent}{2em}

本人在指导老师指导下所完成的毕业论文（设计）及相关的资料（包括图纸、试验记录、原始数据、实物照片、图片、录音带、设计手稿等），知识产权归属绵阳师范学院。本人完全了解绵阳师范学院有关保存、使用毕业论文（设计）的规定，本人授权绵阳师范学院可以将本毕业论文（设计）的全部或部分内容编入有关数据库进行检索，可以采用任何复制手段保存和汇编本毕业论文（设计）。如果发表相关成果，一定征得指导教师同意，且第一署名单位为绵阳师范学院。本人离校后使用毕业论文（设计）或与该论文直接相关的学术论文或成果时，第一署名单位仍然为绵阳师范学院。

本毕业论文（设计）内容不涉及国家秘密、商业秘密及其他需要保密的内容，适用于上述授权。
}

\vspace{2\baselineskip}

{\zihao{4}\songti 论文作者签名：\underline{\hspace{5cm}}\quad 日\quad 期：\underline{\hspace{5cm}}}

\vspace{1\baselineskip}

{\zihao{4}\songti 指导教师签名：\underline{\hspace{5cm}}\quad 日\quad 期：\underline{\hspace{5cm}}}

% ==================== 中文摘要 ====================
\newpage
\setcounter{page}{1}
\pagenumbering{Roman}
\thispagestyle{fancy}

% 题目页标题：黑体小二号居中，段后12磅
\begin{center}
{\zihao{-2}\heiti 本科毕业设计（论文）题目}
\end{center}

\vspace{12bp}

% 学生/教师行：首行缩进14字符，楷体小四号，单倍行距，段后6磅
{\zihao{-4}\kaishu
\hspace{14\ccwd}学\quad\quad 生：张三\par\vspace{6bp}
\hspace{14\ccwd}指导教师：李四\par\vspace{6bp}
}

\vspace{1\baselineskip}

% 摘要：居左不缩进，黑体小四号；正文宋体小四号，1.25倍行距
\noindent{\zihao{-4}\heiti 摘要}：{\zihao{-4}\songti 摘要内容。摘要是对论文内容不加注释和评论的简短陈述，要求扼要说明研究工作的目的、主要材料和方法、研究结果、结论、科学意义或应用价值等，是一篇具有独立性和完整性的短文。篇幅控制在1页以内，约400字。}

% 关键词：段前1行，黑体小四号；词条宋体小四号，中文分号间隔
\vspace{1\baselineskip}

\noindent{\zihao{-4}\heiti 关键词}：{\zihao{-4}\songti 关键词一；关键词二；关键词三；关键词四；关键词五}

% ==================== 英文摘要 ====================
\newpage
\thispagestyle{fancy}

% 英文标题：Times New Roman 加粗小二号居中，段后12磅
\begin{center}
{\zihao{-2}\bfseries The Subject of Graduation Design (Thesis) of MNU}
\end{center}

\vspace{12bp}

% Undergraduate/Supervisor：TNR 小四号，首行缩进14字符，段后6磅
{\zihao{-4}\rmfamily
\hspace{14\ccwd}Undergraduate: San Zhang\par\vspace{6bp}
\hspace{14\ccwd}Supervisor: Si Li\par\vspace{6bp}
}

\vspace{1\baselineskip}

% Abstract：TNR 加粗小四号居左；正文 TNR 小四号
\noindent{\zihao{-4}\bfseries Abstract}: {\zihao{-4} English abstract content goes here. The abstract should correspond to the Chinese abstract and be written in third person, present tense.}

% Key words：段前1行，TNR 加粗小四号；词条 TNR 小四号，英文分号分隔
\vspace{1\baselineskip}

\noindent{\zihao{-4}\bfseries Key words}: {\zihao{-4} keyword one; keyword two; keyword three; keyword four; keyword five}

% ==================== 目录 ====================
\newpage
\thispagestyle{fancy}
\tableofcontents
\newpage

% ==================== 正文 ====================
\setcounter{page}{1}
\pagenumbering{arabic}

\section{绪\quad 论}

绪论应综合评述前人工作，说明论文撰写目的、国内外研究现状、现实意义，提出中心论点。

\subsection{国内研究现状}

正文内容……

\subsection{国外研究现状}

正文内容……

\section{正文章节标题}

正文内容示例。正文统一首行缩进2字符，宋体小四号，多倍行距1.25。

\subsection{二级标题示例}

正文内容……

\subsubsection{三级标题示例}

正文内容……

% ---- 图片示例 ----
% 图居中，图与上方正文空一行，图名在图下方居中，黑体五号

\begin{figure}[htbp]
  \centering
  % \includegraphics[width=0.7\textwidth]{示例图片}
  \caption{图片标题示例}
  \label{fig:example}
\end{figure}

如图~\ref{fig:example} 所示……

% ---- 表格示例 ----
% 三线表，表名在表格上方居中，黑体五号

\begin{table}[htbp]
  \centering
  \caption{表格标题示例}
  \label{tab:example}
  \begin{tabular}{ccc}
    \toprule
    列1 & 列2 & 列3 \\
    \midrule
    数据A & 数据B & 数据C \\
    数据D & 数据E & 数据F \\
    \bottomrule
  \end{tabular}
\end{table}

如表~\ref{tab:example} 所示……

% ---- 公式示例 ----
% 公式居中，编号居右，分章编号

\begin{equation}
  E = mc^2
  \label{eq:example}
\end{equation}

如式~(\ref{eq:example}) 所示……

% ---- 引用示例 ----
% \cite 自动产生上标 [序号]
正文中引用参考文献示例\cite{ref1}。

% ==================== 结论 ====================
% 结论无编号，手动加入目录
\newpage
\addcontentsline{toc}{section}{结\quad 论}
\section*{结\quad 论}

结论是全文总结与归纳，基于理论分析、实验数据得出总观点，要求完整、准确、鲜明，突出研究创新点与新见解。

% ==================== 参考文献 ====================
\newpage
\addcontentsline{toc}{section}{参考文献}

\begin{thebibliography}{99}
\zihao{5}\setlength{\itemsep}{0pt}\setlength{\parsep}{0pt}

\bibitem{ref1} 陈登原. 国史旧闻：第1卷[M]. 北京：中华书局，2000: 29.
\bibitem{ref2} 袁训来，陈哲，肖书海，等. 蓝田生物群[J]. 科学通报，2012, 55(34): 3219.
\bibitem{ref3} 贾东琴，柯平. 面向数字素养的高校图书馆数字服务体系研究[C]// 中国图书馆学会年会论文集: 2011年卷. 北京：国家图书馆出版社，2011: 45-52.

\end{thebibliography}

% ==================== 致谢 ====================
\newpage
\addcontentsline{toc}{section}{致\quad 谢}

% 致谢标题：黑体小三号居中，段后12磅
\begin{center}
{\zihao{-3}\heiti 致\quad 谢}
\end{center}
\vspace{12bp}

本论文的完成，离不开指导教师的悉心指导、同窗好友的帮助以及学校提供的学习平台。在此，向所有给予我帮助和支持的师长、同学、家人致以诚挚的谢意。

% ==================== 附录 ====================
\newpage
\addcontentsline{toc}{section}{附录A\quad 附录名称}

% 附录标题：黑体三号居中，段后12磅
\begin{center}
{\zihao{3}\heiti 附录A\quad 附录名称}
\end{center}
\vspace{12bp}

附录内容。附录可放置冗长公式推导、原始数据、程序代码、调研材料、符号说明等辅助内容。

\end{document}
```

---



## 代码说明

### 1. 文档类

```latex
\documentclass[UTF8, 12pt, a4paper, openany]{article}
```

UTF-8 编码，A4 纸张，12pt 基础字号，章节可在任意页开始。

---

### 2. 字体方案

```latex
\usepackage{ctex}
\usepackage{newtxtext, newtxmath}
```

- `ctex`：中文排版支持，宋体/黑体/楷体/仿宋自动配置
- `newtxtext`：英文正文使用完整的 Times New Roman 字族（含粗体、斜体）
- `newtxmath`：数学公式中的字母和符号也使用 Times 风格

相比旧版 `times` 宏包，`newtx` 系列字体覆盖更完整，是当前 LaTeX 社区的标准推荐方案。

---

### 3. 页面布局

```latex
\geometry{top=3cm, bottom=2.5cm, left=2.5cm, right=2.5cm, ...}
```

严格按规范四边边距。`headsep=1cm` 和 `footskip=1cm` 配合页眉距顶1.5cm、页脚距底1.5cm。

---

### 4. 页眉页脚

```latex
\chead{\zihao{5}\songti 绵阳师范学院202X届本科毕业论文（设计）}
\cfoot{\zihao{-5}\rmfamily \thepage}
```

- 页眉：宋体五号居中（使用时将 `202X` 替换为实际年份）
- 页码：Times New Roman 小五号居中
- 封面/声明页：`\thispagestyle{empty}` 无页眉无页码

---

### 5. 章节标题

```latex
\titleformat{\section}{\centering\linespread{1.5}\selectfont\zihao{3}\heiti}...
```

| 层级 | 字号 | 字体 | 对齐 | 行距 | 段后 |
|------|------|------|------|------|------|
| 一级 `\section` | 三号 | 黑体 | 居中 | 1.5倍 | 12磅 |
| 二级 `\subsection` | 四号 | 黑体 | 居左 | 1.5倍 | 0 |
| 三级 `\subsubsection` | 小四 | 黑体 | 居左 | 1.5倍 | 0 |

`\newcommand{\sectionbreak}{\clearpage}` 实现每章自动分页。

---

### 6. 目录

- 标题："目  录"，宋体小二号加粗居中，段后12磅
- 条目：宋体小四号，点线连接页码
- 三级标题，逐级缩进（0em / 2em / 4em）

---

### 7. 图表标题

```latex
\DeclareCaptionFont{heiticaption}{\zihao{5}\heiti}
\captionsetup[figure]{font=heiticaption, labelfont=heiticaption, labelsep=space, ...}
```

通过 `\DeclareCaptionFont` 自定义字体命令，使图表标题（含"图""表"标签和说明文字）统一为**黑体五号**，完全符合规范要求。

编号按章：图 2-1、表 3-2，每进入新章节计数器重置。

---

### 8. 公式编号

```latex
\renewcommand{\theequation}{\thesection-\arabic{equation}}
```

格式 `(章节号-序号)`，如 (1-3)，按章重置。

---

### 9. 参考文献引用

```latex
\usepackage[numbers, sort&compress, super]{natbib}
```

- `numbers`：数字编号 [1]
- `sort&compress`：多篇引用自动排序压缩 [1-3]
- `super`：自动上标显示

正文直接 `\cite{key}` 即可，无需额外命令。

---

### 10. 结论章节

```latex
\section*{结\quad 论}
\addcontentsline{toc}{section}{结\quad 论}
```

规范中结论在目录里无编号，因此使用 `\section*`（不产生编号），通过 `\addcontentsline` 手动加入目录。致谢、附录同理。

---

### 11. 声明页

- 标题：黑体小二号居中，`\linespread{1.5}\selectfont` 设置1.5倍行距
- 正文：宋体四号，首行缩进2字符
- 签名区：原创性声明前空2行；授权声明作者签名后空1行再接教师签名

---

### 12. 摘要页

**中文：**
- 题目：黑体小二号居中，段后12磅
- 学生/教师行：楷体小四号，`\hspace{14\ccwd}` 精确缩进14个汉字宽度，段后6磅
- "摘要"：黑体小四号居左不缩进
- "关键词"：段前1行（`\vspace{1\baselineskip}`），黑体小四号

**英文：**
- 标题：Times New Roman 加粗小二号居中
- Undergraduate/Supervisor：TNR 小四号，缩进14字符，段后6磅
- "Abstract"/"Key words"：TNR 加粗小四号居左
- Key words 段前1行

---

### 13. 页码规则

| 区域 | 页码 |
|------|------|
| 封面、原创性声明、授权声明 | 无页码 |
| 中文摘要、英文摘要、目录 | 罗马数字 I, II, III |
| 正文（绪论起）至附录 | 阿拉伯数字 1, 2, 3 |

---

### 14. 编译方式

```bash
xelatex main.tex
bibtex main
xelatex main.tex
xelatex main.tex
```

或一键：`latexmk -xelatex main.tex`

---

### 15. 文件结构

```
project/
├── main.tex              % 主文件（即上方代码）
├── figures/              % 图片目录
│   └── 校名图片.pdf
└── refs.bib              % 参考文献（若使用 BibTeX 管理）
```

> 使用前将所有 `202X` 替换为实际毕业届次年份，将示例内容替换为论文实际内容。
