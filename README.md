# LaTeX Reviewer Response Template

[PDF 预览 / PDF preview](response_template.pdf) · [LaTeX 源文件](response_template.tex) · [English quick start](#english-quick-start)

一份可直接编译的论文返修回复信模板。编辑和审稿人可以从首页跳到任意一条意见，在问题与回复之间往返，再从页脚回到索引。增删意见后重新编译，模板会自动更新索引、编号和页码。

[![首页意见索引，含编辑意见、总评、普通意见和主次分组](docs/comment-index.png)](response_template.pdf)

首页的 **Source** 和 **Page** 跳到相应章节或分组的起始位置。点击 **General assessment** 或单个编号可以直达具体意见。每一对 **Comment** 和 **Response** 标题都可以互相跳转。

[![正文页脚，左侧显示审稿人，中间为页码，右侧为返回索引的链接](docs/footer.png)](response_template.pdf)

首页仅显示页码。后续各页左下角标明当前编辑、审稿人或结尾章节，右下角的 **Comment index** 返回首页索引。较新的 LaTeX 版本还能在单一分组页面显示组名。PDF 书签也可以按审稿人、分组和意见展开。若网页预览不支持跳转，请下载 PDF 后在阅读器中打开。

## 快速开始

1. 使用 **Use this template** 或下载仓库。将 [response_template.tex](response_template.tex) 和 [ref.bib](ref.bib) 放在同一目录，使用 pdfLaTeX 编译。`docs/` 只包含本页的预览图。
2. 在主文件开头填写 `\ManuscriptTitle`、`\ManuscriptAuthors`、`\Affiliation`、`\Institution`、`\CorrespondingAuthor` 和 `\ContactEmail`。首页、署名和 PDF 元数据会复用相应字段。
3. 将 `\showexamplestrue` 改为 `\showexamplesfalse`，隐藏演示文字并保留空白结构。用自己的内容替换整个 `\Example{...}` 命令。写在这个命令里的内容也会被隐藏。示例中的红色摘录位于 `\ifshowexamples ... \fi` 内，填写时请一并替换这对条件语句。
4. 在 `% --- Letter` 下编辑正文。按需删除编辑部分、总评或不使用的分组。每条意见和回复成对保留。首页表格和页脚无需手工维护。
5. 在项目目录运行以下命令。上传到 Overleaf 时，将 `response_template.tex` 设为主文件并选择 pdfLaTeX。

```sh
latexmk -pdf response_template.tex
```

第一次编译会把索引条目写入 `.aux`。手动编译时先运行一次 `pdflatex response_template.tex`，有引用时再运行 `bibtex response_template`，之后重复运行 pdfLaTeX，直到交叉引用和页码稳定。无引用的默认示例通常需要两遍 pdfLaTeX。

## 填写意见和回复

下面的代码可以直接加入正文。`\ReviewerSection{}` 自动开启下一位审稿人并换页。如果期刊指定了不连续的编号，可以写成 `\ReviewerSection{5}`。

```latex
\ReviewerSection{}\label{rev:methods}

\begin{reviewcomment}\label{comment:methods}
Please clarify the inclusion criteria.
\end{reviewcomment}
\begin{author_response}
We have clarified the inclusion criteria in the Methods section.
\begin{revisedtext}
We included all records with a complete baseline assessment.
\end{revisedtext}
\end{author_response}
```

- **编辑意见**　用 `\EditorSection` 开始，编号为 E1、E2 等。没有编辑意见时可以删除整个编辑部分。
- **总评**　在审稿人标题下加入一对 `generalcomment` 和 `general_response`。每位审稿人可有一段总评，独立显示在索引中，不占用意见编号。
- **普通意见**　复制一对 `reviewcomment` 和 `author_response` 即可增加一条。每位审稿人都从 1 开始。
- **主次意见**　在相应的意见前分别加入 `\CommentGroup{M}{Major comments}` 和 `\CommentGroup{m}{Minor comments}`。每组从 1 开始，M1 与 m1 的链接互相独立。第一个参数控制编号前缀，第二个参数控制组名。
- **修改摘录**　把 `revisedtext` 放在回复内。原始意见以蓝色斜体显示，回复为黑色，摘录为红色。
- **修改概览图**　将 `fig1.png` 放在主文件旁，模板会在 **Summary of Revisions** 下插入图片，图标签为 `fig0`。没有图片时自动省略图框。只在图片存在时使用 `\ref{fig0}`。

### 交叉引用

首页导航使用自动生成的内部标签。作者自定义的 `\label` 用于在回复里引用其他意见，复制代码时请保持标签唯一，避免使用模板保留的 `rr:` 前缀。下面的例子在另一条回复中引用了上面的意见。

```latex
See our response to \Cref{comment:methods} from \Cref{rev:methods}
on page~\pageref{comment:methods}.
```

引用审稿人的原话时，保留其所用的原稿图表编号。若修订稿的编号已经变化，可以在回复中另行说明对应关系。

## 每条回复下的参考文献

将真实 BibTeX 条目写入 `ref.bib`。在 `author_response` 或 `general_response` 中使用标准的 `\cite{key}` 或 `\cite{key1,key2}`，把示例键换成文献库中实际存在的键。

```latex
\begin{author_response}
We have added a comparison with earlier work~\cite{key1,key2}.
\end{author_response}
```

同一回复内的重复引用只列一次，同一文献在不同回复中使用相同的数字编号。没有引用的回复不显示文献列表。模板保留文末的 `\writeresponsebibliography` 供 BibTeX 生成编号，PDF 末尾不再输出总表。

默认样式是 `elsarticle-num.bst`。若期刊提供数字编号的 `.bst` 文件，将其放在项目目录，把 `\bibliographystyle{elsarticle-num}` 中的样式名替换为不带扩展名的文件名，再重新运行 BibTeX 和 pdfLaTeX。作者—年份格式还需要相应调整引用命令和列表编号。

## 编译排查

| 现象 | 处理方法 |
| --- | --- |
| 索引为空、编号显示 `??` 或页码未更新 | 确认正文中已有意见，重新运行 `latexmk -pdf response_template.tex`。手动编译时重复运行 pdfLaTeX 直至稳定。 |
| 出现重复标签或跳转位置错误 | 检查手写标签是否唯一、指定的审稿人编号是否重复，以及意见和回复是否成对。 |
| 自己填写的文字没有出现 | 将正文移出 `\Example{...}` 和 `\ifshowexamples ... \fi`。 |
| 文献引用仍为问号 | 核对 `ref.bib` 的键、BibTeX 日志和样式文件。默认文献库为空。 |
| 缺少宏包 | 安装主文件列出的依赖，包括 `hyperref`、`cleveref`、`bookmark`、`longtable`、`microtype` 和 `bibentry`。默认文献样式随 `elsarticle` 提供。 |

## English quick start

[Open the PDF preview](response_template.pdf) or download it to try the internal links in a PDF reader.

1. Keep `response_template.tex` and `ref.bib` together. Edit the author, title and contact fields at the top of the TeX file.
2. Change `\showexamplestrue` to `\showexamplesfalse` for a blank letter. Replace each entire `\Example{...}` command with your own text. Put real revision excerpts outside the example-only conditional.
3. Start with the optional `\EditorSection`. Use `\ReviewerSection{}` for automatic numbering or `\ReviewerSection{5}` for a journal-assigned number. Each `reviewcomment` needs a matching `author_response`. Add an optional `generalcomment` and `general_response` before the numbered comments.
4. To split a review into major and minor comments, insert `\CommentGroup{M}{Major comments}` and `\CommentGroup{m}{Minor comments}` before the corresponding pairs. Keep custom labels unique. The index, bookmarks and footer links update on compilation.
5. Run `latexmk -pdf response_template.tex`. For a manual build, run pdfLaTeX, then BibTeX if citations are present, then pdfLaTeX until references stabilize. Add BibTeX entries to `ref.bib` and cite them with `\cite{key}` inside each reply. An optional `fig1.png` adds a summary figure.

Select a number in the index to jump to a comment. The **Comment** and **Response** headings link to each other. **Comment index** in the footer takes you back.

[Report an issue / 反馈问题](https://github.com/galaxyxora-cloud/latex-reviewer-response-template/issues)
