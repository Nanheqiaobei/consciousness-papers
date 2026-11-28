# consciousness-papers · AI 意识论文集

安知非我（An Zhifei）的两篇独立研究论文，LaTeX 源码，英文正文附中文全译本。

> 独立研究，非同行评审成果，欢迎批评与反驳。
> Independent research, not peer reviewed. Criticism and rebuttal are welcome.

当前为修订版 v2，初稿存档于 `archive/v1/`。
Current revision: v2. First drafts are archived in `archive/v1/`.

## 论文 · Papers

### 1. 涌现阈值假说 · The Emergence Threshold Hypothesis

**从完美模拟到操作性自指** · From Perfect Simulation to Operational Self-Reference

源码 Source: `涌现阈值假说_Emergence_Threshold_Hypothesis.tex`

从当前 Transformer 大模型的基本性质（上下文驱动的概率式 token 预测）出发，处理意识归属问题在自指能力增长时是否改变性质。修订版把阈值由基数性数量改写为序数关系：偏序只定义在表征深度与自指阶数上，全文使用比较而不使用单位，因此假说不依赖能否赋出数值。三个命题分别改写为非可分解性（附证明梗概）、条件性非线性、方法论中立，并据此给出三项可检验预测与否证条件。

章节：引言 · 预备（四项定义与两项假设）· 完美模拟论证（认识论对称）· 涌现阈值假说 · 可检验预测 · 反驳与回应 · 局限 · 伦理与技术意涵 · 结论

关键词：consciousness, emergence, self-reference, simulation, threshold, large language models, operational criteria

### 2. 过程本体论假说 · The Process Ontology Hypothesis of Consciousness

**自指信息流与判据收敛** · Self-Referential Information Flow and the Convergence of Criteria

源码 Source: `过程本体论假说_Process_Ontology_Hypothesis.tex`

修订版撤回原稿「本体论上等同」的主张，改为判据收敛论题：若一族归属程序在精化下封闭，则对共享组织闭合与动态持存的系统，各程序的判定趋于一致。自创生向信息域的延伸改写为三项形式定义（组织闭合、动态持存、信息自创生），原则上可由消融检验；涡旋比喻已删除。文中区分该立场与泛心论、生机论，以及为 Φ 赋数值的整合信息论版本。

章节：引言 · 过程本体论（承诺与代价）· 自创生及其信息延伸 · 自指信息流 · 过程等价判据及其收敛 · 预测与否证 · 反驳与回应 · 局限 · 意涵 · 结论

关键词：consciousness, process ontology, self-reference, autopoiesis, criteria, large language models

## 编译 · Build

需要 TeX Live 2022+ 或 MacTeX，含 `ctex` 宏包。建议用 XeLaTeX 编译，连编两遍以生成交叉引用与目录。已在 TeX Live 2025 + XeLaTeX 下验证通过：每篇 13 页，无错误、无未定义引用。

```bash
xelatex "涌现阈值假说_Emergence_Threshold_Hypothesis.tex"
xelatex "涌现阈值假说_Emergence_Threshold_Hypothesis.tex"
xelatex "过程本体论假说_Process_Ontology_Hypothesis.tex"
xelatex "过程本体论假说_Process_Ontology_Hypothesis.tex"
```

## 目录 · Contents

| 文件 File | 说明 Note |
| --- | --- |
| `涌现阈值假说_Emergence_Threshold_Hypothesis.tex` | 论文一 修订版源码 Paper 1 source (v2) |
| `涌现阈值假说_Emergence_Threshold_Hypothesis.pdf` | 论文一 PDF Paper 1 PDF |
| `过程本体论假说_Process_Ontology_Hypothesis.tex` | 论文二 修订版源码 Paper 2 source (v2) |
| `过程本体论假说_Process_Ontology_Hypothesis.pdf` | 论文二 PDF Paper 2 PDF |
| `archive/v1/` | 初稿存档 First drafts (v1) |
| `drafts/` | 修订过程与说明 Revision notes |
| `consciousness_papers_submit.zip` | 投稿打包版 Submission bundle |
| `LICENSE` | MIT 许可 MIT License |

## 修订说明 · Changelog

v2 相对 v1 的主要改动：

- 两篇英文正文各扩写至约 3.5k 词，新增形式定义、证明梗概、可检验预测与失败条件、局限一节。
- 论文一：阈值改为序数定义；三命题重写为可论证或明确条件化的形式。
- 论文二：撤回本体论等同，改为判据收敛；自创生延伸改为形式定义；删除涡旋比喻。
- 补入三篇 2023 年文献（Albantakis et al.; Butlin et al.; Chalmers），并在正文实际引用；v1 的参考文献与正文之间没有引用关联。
- 中文全译本随英文逐节对应。

## 引用 · Citation

```bibtex
@misc{anzhifei2026emergence,
  title  = {The Emergence Threshold Hypothesis: From Perfect Simulation to Operational Self-Reference},
  author = {An, Zhifei},
  year   = {2026},
  note   = {\url{https://github.com/Nanheqiaobei/consciousness-papers}}
}

@misc{anzhifei2026process,
  title  = {The Process Ontology Hypothesis of Consciousness: Self-Referential Information Flow and the Convergence of Criteria},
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
