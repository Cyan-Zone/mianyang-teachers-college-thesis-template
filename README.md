# 绵阳师范学院本科毕业设计（论文）LaTeX 模板

Mianyang Teachers' College (MTC) undergraduate thesis LaTeX template, based on the official *Format Specification for Undergraduate Graduation Design (Thesis) — Science and Engineering (2026 Revision)*.

依据绵阳师范学院《理工科本科毕业设计（论文）格式规范（2026 修订版）》编制的非官方 LaTeX 模板，供有 LaTeX 排版需求的同学使用。**提交前请以学校教务处发布的最新官方文件为准。**

> ⚠️ 本模板为民间维护，与绵阳师范学院官方无关。如学校格式规范更新，请以官方 Word 模板为准，并欢迎提 Issue / PR 反馈。

## 效果预览

编译效果见 [main.pdf](main.pdf)。

## 使用方法

### 编译

```bash
xelatex main.tex
xelatex main.tex   # 再编译一遍以生成目录和交叉引用
```

- 引擎：**XeLaTeX**（需中文字体支持）
- 参考文献：模板使用 `thebibliography` 手动环境，无需 BibTeX
- 推荐 IDE：TeX Live + VS Code（LaTeX Workshop）或 Overleaf（需将编译器设为 XeLaTeX）
- 系统需安装字体：宋体（SimSun）、黑体（SimHei）、楷体（KaiTi）、Times New Roman（Windows 自带；Linux 可用 fandol / NSTeX 字体替代）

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

| 项目 | 要求 |
|---|---|
| 页面 | A4，上 3cm、下 2.5cm、左右各 2.5cm |
| 页眉 | 宋体五号居中「绵阳师范学院202X届本科毕业论文（设计）」 |
| 正文 | 宋体小四号，首行缩进 2 字符，1.25 倍行距 |
| 一级标题 | 黑体三号居中，另起一页 |
| 图表 | 黑体五号，分章编号（图 X-Y / 表 X-Y），三线表 |
| 公式 | 分章编号 (X-Y)，居中 |
| 参考文献 | 顺序编码制，引用为上标 [X] |

完整规范见 [docs/格式规范-理工科-2026修订版.md](docs/格式规范-理工科-2026修订版.md)。

## 常见问题

- **页眉年份**：搜索 `\chead` 修改「202X届」为你的届别
- **目录不更新**：连续编译两遍
- **字体报错**：确认使用 XeLaTeX 引擎；Linux 下若缺少中文字体，可安装 `fandol` 字体包

## 许可证

- 本仓库中的 **LaTeX 模板代码**（`main.tex`）采用 [MIT License](LICENSE) 授权
- `word-template/` 中的官方 Word 模板及 `docs/` 中的格式规范整理稿，**版权归绵阳师范学院所有**，仅供校内师生学习参考使用
- 本模板为非官方项目，与绵阳师范学院教务处无隶属关系

## 贡献

如发现模板与学校规范不一致、或学校发布了新版规范，欢迎：

- 提交 [Issue](../../issues) 反馈问题
- 提交 Pull Request 改进模板
