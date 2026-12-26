# LaTeX Reviewer Response Template

[PDF 预览 / PDF preview](response_template.pdf) · [LaTeX 源文件](response_template.tex) · [English quick start](#english-quick-start)

首页在稿件信息下以 **Dear Editor and Reviewers,** 开篇，先概述本轮修改，再列出可点击的意见索引。正文按审稿人逐条回复。末页总结修改对研究结论的影响，并附上署名和联系方式。预览中的稿件、姓名和联系信息均为虚构示例。

[![回复信首页，含稿件信息、修改概述和逐条意见索引](docs/comment-index.png)](response_template.pdf)

每位审稿人在索引中占一行，意见从 1 开始编号。点击审稿人或页码跳到相应章节，点击数字直达具体意见。**Comment** 和 **Response** 标题可以互相跳转。正文页脚右侧的 **Comment index** 返回索引。

[![正文页脚，左侧显示审稿人，中间为页码，右侧为返回索引的链接](docs/footer.png)](response_template.pdf)

## 快速开始

1. 使用 **Use this template** 或下载仓库。将 [response_template.tex](response_template.tex) 和 [ref.bib](ref.bib) 放在同一目录，用 pdfLaTeX 编译。`docs/` 只包含本页的预览图。
2. 将主文件开头的 `\showexamplestrue` 改成 `\showexamplesfalse`。这会隐藏演示内容，保留称呼、章节、导航、回复结构与署名位置。
3. 在 `Letter fields` 区域填写稿件信息、开头、修改概述和结尾。无需在文末重复填写。仅在演示模式下，模板才会为留空的字段补入示例。
4. 在 `% --- Letter` 下按需增删总评、意见和回复。用自己的文字替换整个 `\Example{...}` 命令。实际修改摘录请写在 `\ifshowexamples ... \fi` 之外。
5. 在项目目录中运行下面的命令。使用 Overleaf 时，将 `response_template.tex` 设为主文件并选择 pdfLaTeX。

```sh
latexmk -pdf response_template.tex
```

第一次编译会把索引条目写入 `.aux`。手动编译时先运行一次 `pdflatex response_template.tex`，有引用时再运行 `bibtex response_template`，之后重复运行 pdfLaTeX 直至页码和交叉引用稳定。若网页预览不支持跳转，请下载 PDF 后在阅读器中打开。

## 填写首页与末页

在文件开头找到对应命令，直接编辑最后一对花括号中的内容。自填文字会保留在正式版本中。

| 位置 | 命令 | 建议填写的内容 |
| --- | --- | --- |
| 首页题头 | `\ManuscriptTitle`、`\ManuscriptAuthors` | 论文题名、全体作者。两者也用于 PDF 元数据。 |
| 投稿信息 | `\JournalName`、`\ManuscriptID`、`\RevisionRound` | 期刊、稿件编号和返修轮次。编号只填实际值，轮次可写 `Revision 1`。 |
| 称呼之后 | `\OpeningText` | 简短致谢，并指出本轮最重要的修改。 |
| 修改概述 | `\RevisionSummary` | 说明改了什么、改在何处。可用自然段或 `enumerate` 列表。 |
| 末页总结 | `\ClosingSummary`、`\ClosingThanks` | 概括修改澄清了什么、哪些限制仍然存在，再向编辑和审稿人致谢。 |
| 署名 | `\SignOff`、`\CorrespondingAuthor`、`\SignatureRole` | 落款、签名人和签名身份。通讯作者留空时使用全体作者署名。 |
| 联系信息 | `\Affiliation`、`\Institution`、`\PostalAddress`、`\ContactEmail`、`\ResponseDate` | 院系、机构、通信地址、邮箱和日期。邮箱按原样填写，保留下划线。 |

正式模式下可选项留空即可隐藏。首页索引会跟随概述排版。概述较长或附图较大时，索引可延续至下一页，页脚链接仍会返回索引所在位置。

[![回复信末页，含研究结论的适用范围、致谢、通讯作者署名及联系方式](docs/closing.png)](response_template.pdf)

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
- **修改摘录**　把 `revisedtext` 放在回复内。原始意见以蓝色斜体显示，回复为黑色，摘录为红色。
- **修改概览图**　将 `fig1.png` 放在主文件旁，模板会在修改概述与意见索引之间插入图片，图标签为 `fig0`。没有图片时自动省略图框。只在图片存在时使用 `\ref{fig0}`。

<details>
<summary>可选设置 · 审稿报告已明确划分主次意见时使用</summary>

若需沿用期刊的分组，在相应的第一条意见前分别插入 `\CommentGroup{M}{Major comments}` 和 `\CommentGroup{m}{Minor comments}`。第一个参数是编号前缀，第二个参数是组名。每组从 1 开始，首页索引按组分行。省略这两条命令即可使用默认的连续编号。

</details>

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

1. Keep `response_template.tex` and `ref.bib` together. Change `\showexamplestrue` to `\showexamplesfalse` to remove the fictional examples. Enter your manuscript details in **Letter fields**. Empty optional fields are omitted.
2. Write the paragraph after **Dear Editor and Reviewers,** in `\OpeningText`. Use `\RevisionSummary` to describe the main changes and where to find them. The index follows the summary and the optional `fig1.png`.
3. Replace each entire `\Example{...}` with your own text. Keep each `reviewcomment` paired with an `author_response`. Use `\ReviewerSection{}` to start the next reviewer. Comment numbers restart at 1. Custom labels must be unique.
4. In `\ClosingSummary`, explain how the revisions affect the interpretation and what remains uncertain. Edit `\ClosingThanks` and `\SignOff`, then supply the corresponding author, role, affiliation, address, email and date. Leaving `\CorrespondingAuthor` empty uses the author list for the signature.
5. Run `latexmk -pdf response_template.tex`. For a manual build, run pdfLaTeX, then BibTeX if citations are present, then pdfLaTeX until references stabilize. Add BibTeX entries to `ref.bib` and cite them with `\cite{key}` inside each reply.

Select a number in the index to jump to a comment. The **Comment** and **Response** headings link to each other. **Comment index** in the footer takes you back.

[Report an issue / 反馈问题](https://github.com/galaxyxora-cloud/latex-reviewer-response-template/issues)
