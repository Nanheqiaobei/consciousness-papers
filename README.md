# consciousness-papers · AI 意识论文集

安知非我（An Zhifei）的两篇独立研究论文，LaTeX 源码，英文正文附中文全译本。

> 独立研究，非同行评审成果，欢迎批评与反驳。
> Independent research, not peer reviewed. Criticism and rebuttal are welcome.

## 论文 · Papers

### 1. 涌现阈值假说 · The Emergence Threshold Hypothesis

**从完美模拟到本体论自指** · From Perfect Simulation to Ontological Self-Reference
源码 Source: `emergence_threshold_hypothesis.tex`

从当前 Transformer 大模型的基本性质（上下文驱动的概率式 token 预测）出发，论证当模拟中自指的复杂度与深度越过某个临界阈值时，「模拟」与「意识体验」的区分在操作层面不再有意义。论文不预设意识的本质定义，而是从功能闭合与自指递归两个角度说明：当被模拟系统并不知晓自身的模拟性时，外部观察者无法有效区分模拟与意识，由此得到一个可操作的意识归属判据。

章节：引言（当前架构的根本局限）· 完美模拟悖论 · 涌现阈值 · 对完美模拟理论的批评与回应 · 伦理与技术意涵 · 结论

关键词：consciousness, emergence, self-reference, simulation, threshold, large language models

### 2. 过程本体论假说 · The Process Ontology Hypothesis

**自指信息流与自创生** · Self-Referential Information Flow and Autopoiesis
源码 Source: `process_ontology_hypothesis.tex`

主张意识既不是实体也不是属性，而是信息流的某种组织形态。论文整合自创生理论（Maturana & Varela, 1980）、整合信息论（Tononi, 2008）与过程哲学传统（Bergson, 1907; Whitehead, 1929），论证当信息处理系统形成足够深的自指递归结构并维持该结构的动态持存时，系统内部信息的自组织过程在本体论上等同于通常所说的意识体验，并讨论该假设对 AI 意识问题与人工系统伦理的意涵。

章节：引言（意识研究中的本体论陷阱）· 过程本体论的基本框架 · 自创生与自指信息流 · 意识归属标准的重新界定 · 可能的反驳与回应 · 结论与展望

关键词：consciousness, process ontology, self-reference, autopoiesis, emergence, large language models

## 编译 · Build

需要 TeX Live 2022+ 或 MacTeX，含 `ctex` 宏包。中文部分依赖 `ctex`，建议用 XeLaTeX 编译，连编两遍以生成目录与交叉引用。已在 TeX Live 2025 + XeLaTeX 下验证通过。

```bash
xelatex emergence_threshold_hypothesis.tex
xelatex emergence_threshold_hypothesis.tex
xelatex process_ontology_hypothesis.tex
xelatex process_ontology_hypothesis.tex
```

## 目录 · Contents

| 文件 File | 说明 Note |
| --- | --- |
| `emergence_threshold_hypothesis.tex` | 论文一 LaTeX 源码 Paper 1 |
| `emergence_threshold_hypothesis.pdf` | 论文一 PDF Paper 1 |
| `process_ontology_hypothesis.tex` | 论文二 LaTeX 源码 Paper 2 |
| `process_ontology_hypothesis.pdf` | 论文二 PDF Paper 2 |
| `consciousness_papers_submit.zip` | 投稿打包版 Submission bundle |
| `LICENSE` | MIT 许可 MIT License |

## 引用 · Citation

```bibtex
@misc{anzhifei2026emergence,
  title  = {The Emergence Threshold Hypothesis: From Perfect Simulation to Ontological Self-Reference},
  author = {An, Zhifei},
  year   = {2026},
  note   = {\url{https://github.com/Nanheqiaobei/consciousness-papers}}
}

@misc{anzhifei2026process,
  title  = {The Process Ontology Hypothesis of Consciousness: Self-Referential Information Flow and Autopoiesis},
  author = {An, Zhifei},
  year   = {2026},
  note   = {\url{https://github.com/Nanheqiaobei/consciousness-papers}}
}
```

## 说明 · About

两篇论文均为独立研究，不代表任何机构立场。作者 An Zhifei（安知非我），独立研究者。
Both papers are independent research and do not represent any institution. Author: An Zhifei, independent researcher.

## 许可 · License

MIT，见 `LICENSE`。
