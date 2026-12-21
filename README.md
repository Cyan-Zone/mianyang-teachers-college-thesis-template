# 绵阳师范学院本科毕业设计（论文）LaTeX 模板

Mianyang Teachers' College (MTC) undergraduate thesis LaTeX template, based on the official *Format Specification for Undergraduate Graduation Design (Thesis) — Science and Engineering (2026 Revision)*.

依据绵阳师范学院《理工科本科毕业设计（论文）格式规范（2026 修订版）》编制的非官方 LaTeX 模板，供有 LaTeX 排版需求的同学使用。**提交前请以学校教务处发布的最新官方文件为准。**

> ⚠️ 本模板由智能制造学院 2024 级同学制作并开源，严格对照学校 2026 修订版格式规范编制。学校后续如有更新，请以官方 Word 模板为准；如发现模板有偏差或可改进之处，欢迎提 Issue 或 PR 反馈。

## 效果预览

编译效果见 [main.pdf](main.pdf)。

## 运行环境

| 项目      | 要求                                                       |
| ------- | -------------------------------------------------------- |
| TeX 发行版 | **TeX Live 2022 及以上**（或 MacTeX 2022+、MiKTeX 22+）         |
| 编译引擎    | **XeLaTeX**（模板依赖 `ctex` 宏包处理中文，pdfLaTeX / LuaLaTeX 均不适用） |
| 参考文献    | 使用 `thebibliography` 手动环境，**无需 BibTeX / biber**          |

### 字体依赖

模板通过 `ctex` 宏包调用中文宋体（\songti）、黑体（\heiti）、楷体（\kaiti），正文西文字体设为 Times New Roman。各平台情况：

- **Windows**：宋体、黑体、楷体、Times New Roman 均为系统自带，开箱即用。
- **Linux**（Ubuntu / Debian / Arch 等）：安装 `fandol`（思源黑体/宋体）或 `noto-fonts-cjk` 提供中文字体；西文字体可用 TeX Live 自带的 `TeX Gyre Termes` 替代 Times New Roman，若 `\setmainfont{Times New Roman}` 报错，请改为 `\setmainfont{TeX Gyre Termes}`。
- **macOS**：系统默认无 SimSun / SimHei / KaiTi 这三个 PostScript 字体名，建议安装 Windows 字体包（`ttf-sim` 系列）或手动替换 `main.tex` 中的字体名为 macOS 对应字体（如 `Songti SC`、`Heiti SC`、`Kaiti SC`）。
- **Overleaf**：Overleaf 环境下找不到 Times New Roman，**需将 [main.tex 第 14 行](main.tex#L14) 的 `\setmainfont{Times New Roman}` 改为 `\setmainfont{TeX Gyre Termes}`**，否则编译报错。

### 推荐工具

- 本地编译：TeX Live + VS Code（LaTeX Workshop 插件，编译器选择 xelatex）
- 云端编译：Overleaf（请按上方说明处理字体，编译器选 XeLaTeX）

## 使用方法

### 编译

```bash
xelatex main.tex
xelatex main.tex   # 再编译一遍以生成目录和交叉引用
```

### 编写论文

打开 [main.tex](main.tex)，按注释提示替换以下内容：

1. **封面**：题目、学院、专业、姓名、学号、指导教师、论文工作时间
2. **原创性声明 / 使用授权声明**：打印后手写签名
3. **中英文摘要**：题目、摘要内容、关键词
4. **正文**：各章节内容，含图、表、公式、参考文献引用示例
5. **参考文献**：在 `thebibliography` 环境中按规范格式录入
6. **结论、致谢、附录**：替换示例文字

图片请放入 `figures/` 目录，使用 `\includegraphics{文件名}` 引用（无需写扩展名）。

## 目录结构

```
├── main.tex                  # LaTeX 模板源文件（含格式说明注释）
├── main.pdf                  # 编译效果预览
├── figures/                  # 图片目录
├── word-template/             # 学校官方 Word 模板（理工科，2026 年修订）
└── docs/
    ├── 格式规范-理工科-2026修订版.md   # 格式规范的 Markdown 整理稿
    ├── LaTeX速查手册.md               # 常用 LaTeX 命令速查
    └── 绵阳师范学院论文LaTeX模板v3.md  # 模板代码历史备份
```

## 格式规范要点

| 项目   | 要求                            |
| ---- | ----------------------------- |
| 页面   | A4，上 3cm、下 2.5cm、左右各 2.5cm    |
| 页眉   | 宋体五号居中「绵阳师范学院202X届本科毕业论文（设计）」 |
| 正文   | 宋体小四号，首行缩进 2 字符，1.25 倍行距      |
| 一级标题 | 黑体三号居中，另起一页                   |
| 图表   | 黑体五号，分章编号（图 X-Y / 表 X-Y），三线表  |
| 公式   | 分章编号 (X-Y)，居中                 |
| 参考文献 | 顺序编码制，引用为上标 \[X]              |

完整规范见 [docs/格式规范-理工科-2026修订版.md](docs/格式规范-理工科-2026修订版.md)。

## 常见问题

- **页眉年份**：搜索 `\chead` 修改「202X届」为你的届别
- **目录不更新**：连续编译两遍
- **字体报错**：确认使用 XeLaTeX 引擎；字体缺失请先阅读上方「运行环境 → 字体依赖」的平台说明

## 许可证

- 本仓库中的 **LaTeX 模板代码**（`main.tex`）采用 [MIT License](LICENSE) 授权
- `word-template/` 中的官方 Word 模板及 `docs/` 中的格式规范整理稿，**版权归绵阳师范学院所有**，仅供校内师生学习参考使用
- 本模板为非官方项目，与绵阳师范学院教务处无隶属关系

## 贡献

如发现模板与学校规范不一致、或学校发布了新版规范，欢迎：

- 提交 [Issue](../../issues) 反馈问题
- 提交 Pull Request 改进模板

## 写给每一位找到这个仓库的同志！

你好呀！

很高兴你能找到这里。看到这份模板，或许意味着我们之间有着一份来自绵阳师范学院的缘分。

制作这份模板时，我尽可能对照学校 **2026 年修订版论文格式规范**，逐项调整排版细节，只希望能帮你少一些与 Word 格式反复较劲的烦恼，少熬几个为了调整页边距、字体和行距的夜晚。

毕竟，时间应该留给更重要的事情：你的实验、你的思考，以及论文中那些只有你自己才能写出来的内容。

如果你在使用过程中遇到编译报错、字体缺失、格式异常等问题，或者对 LaTeX 的使用有任何疑问，都欢迎通过邮件联系我：

📧 **[cyanzone1205@gmail.com](mailto:cyanzone1205@gmail.com)**

我看到后会尽量回复，也欢迎你提出改进建议，让这份模板变得更加完善。

最后，想对正在使用这份模板的你说几句话：

愿你实验顺利，论文无忧，答辩一切顺利，一次通过。

也愿多年以后，当你回望这段大学时光时，依然记得在绵阳师范学院度过的那些日子，记得曾经的热爱、好奇与认真，并始终保留探索世界的勇气。

如果这份 LaTeX 模板确实帮到了你，希望你能在 GitHub 上为这个仓库点亮一颗 **Star ⭐**。这不仅是对这份工作的认可，也是我继续维护和完善它的一份动力。

**前程似锦，我们高处见！** 🎓
