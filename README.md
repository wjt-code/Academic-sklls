# Academic Skills

This repository stores reusable Codex skills for academic research writing, manuscript revision, figure planning, citation checking, rebuttal preparation, batch literature extraction, and long-term research workflow construction.

本仓库用于保存和管理适合科研写作、文献精读、证据链整理和论文生产流程的 Codex skills。当前重点面向 SCI 论文、综述、基金申请、图件表达、引用核查、数据可用性说明、返修回复和批量文献结构化抽取。

## Included Skill Sets

### 1. nature-skills

Source: https://github.com/Yuan1z0825/nature-skills

Path:

```text
upstream/nature-skills/
```

This is a lightweight Nature-style skill collection. It is useful for direct task-level work, such as English polishing, figure improvement, citation support, data availability statements, paper-to-PPT conversion, literature reading, and academic search.

Installed skills include:

- `nature-academic-search`
- `nature-citation`
- `nature-data`
- `nature-figure`
- `nature-paper2ppt`
- `nature-polishing`
- `nature-reader`
- `nature-response`
- `nature-writing`

### 2. Nature-Paper-Skills

Source: https://github.com/Boom5426/Nature-Paper-Skills

Path:

```text
upstream/Nature-Paper-Skills/
```

This is a fuller manuscript production workflow. It is better suited for project-level paper development, including paper bootstrapping, claim-evidence alignment, manuscript optimization, results revision, figure planning, citation verification, submission audit, and rebuttal writing.

Installed skills include:

- `paper-workflow`
- `paper-bootstrap`
- `manuscript-optimizer`
- `results-section-revision`
- `figure-planner`
- `citation-verifier`
- `data-availability`
- `scientific-writing`
- `submission-audit`
- `rebuttal-response`
- `academic-researcher`
- `paper-analyzer`
- `results-analysis`
- `paper-reviewer`
- `academic-presentations`
- `conference-paper-writing`
- `reference-audit-guide`
- `nature-portfolio-playbook`

### 3. Literature Extraction Skills

Sources:

- https://github.com/brunoasm/my_claude_skills
- https://github.com/kesslerio/MinerU-PDF-parser-openclaw-skill

Path:

```text
upstream/literature-extraction/
```

This group is for batch PDF processing and accurate structured extraction from scientific literature.

Installed skills include:

- `extract_from_pdfs`
- `mineru-pdf-parser`

Recommended use:

```text
先用 mineru-pdf-parser 把 PDF 转成结构化 Markdown，再用 extract_from_pdfs 提取文献证据表。
```

For Quaternary geology, use a stable extraction schema:

```text
用 extract_from_pdfs 批量精读这个文件夹中的 PDF，提取题名、作者、年份、DOI、研究区、研究问题、样品类型、测年方法、10Be/26Al 年代、误差、地貌证据、古气候解释和主要不确定性。不要编造缺失信息；不确定字段标记为 uncertain。
```

## Recommended Use

For a full manuscript, start with:

```text
用 paper-workflow 帮我判断这篇论文下一步应该调用哪个 skill。
```

For a new paper project:

```text
用 paper-bootstrap 帮我为这篇第四纪冰川论文建立论文项目结构和 source of truth。
```

For logic and evidence-chain revision:

```text
用 manuscript-optimizer 检查这篇论文的问题链、证据链和结论链是否一致。
```

For Results revision:

```text
用 results-section-revision 帮我重写 Results，要求每个小节围绕一个核心发现。
```

For Nature-style English polishing:

```text
用 nature-polishing 润色下面这段英文，保持第四纪地质、冰川地貌和宇宙成因核素测年的术语准确。
```

For figure planning:

```text
用 figure-planner 规划这篇论文的主图，每张图只支撑一个核心结论。
```

For citation checking:

```text
用 citation-verifier 检查这些引用是否真正支撑文中的判断，不要编造文献。
```

For reviewer response:

```text
用 rebuttal-response 帮我组织审稿意见回复，要求逐条回应、指出修改位置、避免过度承诺。
```

## Local Installation Note

These skills should be installed under:

```text
C:\Users\dell\.codex\skills
```

After installing or updating skills, restart Codex so the new skills are picked up.

## Long-Term Plan

The recommended long-term structure is:

```text
skills/
  upstream/
    nature-skills/
    Nature-Paper-Skills/
    literature-extraction/
  custom/
    quaternary-glacier-writing/
    cosmogenic-nuclide-review/
    landslide-chronology-analysis/
    glacial-geomorphology-figure/
    quaternary-batch-paper-extractor/
```

The upstream folders preserve the original public projects. The future `custom/` folder can store research-field-specific skills for Quaternary glaciation, Tibetan Plateau paleoglacier evolution, 10Be/26Al exposure dating, basal thermal regime analysis, paleolandslide chronology, slope stability, and paleoclimate reconstruction.
