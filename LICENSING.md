# 许可范围 / Licensing scope

**v1.0.1 · 2026-12-27** · [MITNC-1.1](LICENSE) · `LicenseRef-MITNC-1.1`

## 本版适用范围

作者按 [MITNC-1.1](LICENSE) 提供下列有权独立授权的原创内容。除非另有标注，本版新增的原创说明和这些内容的后续原创修订也适用这份许可。

- `formal/lean/` 中自写的 Lean 源码和验证脚本、`scripts/` 和 `reproduce.py` 中的原创程序，以及本版独立编写的证明导读、复现说明和验证说明。

## 保留原授权的内容

`sources/`、`evidence/`、`reports/`、`output/`、`reference_results/`、`provenance/` 及 `formal/lean/` 内的文献快照和核验记录不在本次授权内。已发布的文稿和 PDF 保留 CC BY 4.0。OBELiX 上游快照、原许可和署名见[第三方说明](THIRD_PARTY_NOTICES.md)。此前的 [MIT](LICENSE-MIT.txt) 和 [CC BY 4.0](LICENSE-CC-BY-4.0.txt) 授权仍适用。

[此前的授权](https://github.com/SHIN09-git/obelix-error-floor-audit/blob/c230cade2814d55bccaf783e4a3761e5c9dfd424/LICENSING.md)保持有效。已经按原许可提供的内容，即使也收录在本版，仍可按原许可使用。未列入上述范围的材料、他人贡献、上游依赖和单独标明许可的文件沿用各自条款。本许可不对事实或数学结论本身附加使用条件。

## English

[MITNC-1.1](LICENSE) applies to the following original contributions that the author can license independently. It also covers new project-authored notes in this edition and later original revisions of the listed materials unless marked otherwise.

- Project-authored Lean sources and verification scripts in `formal/lean/`, original code in `scripts/` and `reproduce.py`, and this edition’s independently written proof guides, reproduction notes and validation notes.

**Retained terms.** The source snapshots, evidence, reports, PDFs, reference results, provenance and archived reference and verification records under `formal/lean/` keep their earlier terms. The deposited manuscript and PDF remain CC BY 4.0. For the upstream OBELiX snapshots, licenses and credits, see [third-party notices](THIRD_PARTY_NOTICES.md). Prior [MIT](LICENSE-MIT.txt) and [CC BY 4.0](LICENSE-CC-BY-4.0.txt) grants remain available on their original terms.

[Previous grants](https://github.com/SHIN09-git/obelix-error-floor-audit/blob/c230cade2814d55bccaf783e4a3761e5c9dfd424/LICENSING.md) remain available on their original terms, including for material also present in this edition. Other material, third-party contributions, dependencies and separately licensed files keep their respective terms. This notice imposes no additional conditions on facts or mathematical results.

<details>
<summary>旧版许可与署名记录 / Previous edition only</summary>

以下说明对应[变更前的版本](https://github.com/SHIN09-git/obelix-error-floor-audit/blob/c230cade2814d55bccaf783e4a3761e5c9dfd424/LICENSING.md)，许可文件链接已按本版文件名更新。

本仓库使用按文件类别区分的许可。旧版 MIT 文本不覆盖第三方快照，也不将论文改为软件许可。

| 路径或内容 | 适用许可与署名 |
|---|---|
| `reproduce.py`、`scripts/*.py`、`formal/lean/*.lean`、`formal/lean/Mard/*.lean`、`formal/lean/verify.ps1`、`.github/workflows/`、构建和仓库配置 | MIT；Copyright (c) 2026 JIN HANZHE |
| 原创 Markdown 文档、`output/pdf/obelix_error_floor_audit.pdf`、`CITATION.cff` | CC BY 4.0；JIN HANZHE，2026 |
| 原创验证证据及来源记录 `formal/lean/verification/`、`formal/lean/reference/`；原创审计整理与派生结果：`reports/`、`reference_results/`、`provenance/`、`RELEASE_MANIFEST.json`、`evidence/round5/original_facts.json`、`evidence/round11/*_queue.json` | 原创贡献采用 CC BY 4.0；JIN HANZHE，2026；保留其中记载的上游及文献署名 |
| `evidence/round3/upstream_*`、`evidence/round11/upstream_*` | OBELiX 上游 CC BY 4.0；按 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) 署名 |
| `sources/obelix_LICENSE.txt` | 随上游快照保留的原许可文本 |

完整文本：[MIT](LICENSE-MIT.txt)、[CC BY 4.0](LICENSE-CC-BY-4.0.txt)。本项目只对其有权许可的原创贡献适用上述许可；第三方原始内容的权利不因本仓库署名而改变。原始论文 PDF、字体和第三方 Python 库均未随仓库再分发。

引用文献与遵守许可是两件事。复用 OBELiX 数据时，应保留 OBELiX 的署名、来源链接和 CC BY 4.0 链接；复用本审计的正文或改编分析时，应署名 JIN HANZHE，说明改动，并链接本审计及其 CC BY 4.0 许可。本研究的固定版本入口为 [v1.0.0 发布页](https://github.com/SHIN09-git/obelix-error-floor-audit/releases/tag/v1.0.0)，尚无 DOI。

### English

Original software and configuration are licensed under MIT. Original manuscript text, documentation and audit contributions are licensed under CC BY 4.0. Upstream OBELiX files remain under their upstream CC BY 4.0 license and attribution, including when their data appear in derived audit tables. These licenses apply only to rights held in the respective contributions. Original-paper PDFs, fonts and third-party Python libraries are not redistributed.

The path table above controls scope; the earlier MIT text does not relicense the upstream snapshots or the manuscript. See the [third-party notices](THIRD_PARTY_NOTICES.md) for source attribution and unchanged-file details.


Lean、mathlib 和 lean4checker 等下载依赖保留各自许可；本仓库不分发它们的源代码或编译缓存。Lean, mathlib and lean4checker dependencies retain their own licenses and are not bundled.

</details>
