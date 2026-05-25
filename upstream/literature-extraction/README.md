# Literature Extraction Skills

This folder stores skills for batch literature reading, PDF parsing, and structured information extraction.

## Installed Skills

### extract_from_pdfs

Source: https://github.com/brunoasm/my_claude_skills

Local installed name:

```text
extract_from_pdfs
```

Main use:

- Batch extraction from scientific PDF files
- Structured extraction with predefined fields
- Abstract screening before full extraction
- Evidence-table style output for downstream review

Recommended for Quaternary geology workflows:

```text
用 extract_from_pdfs 批量精读这个文件夹中的 PDF，提取题名、作者、年份、DOI、研究区、研究问题、样品类型、测年方法、10Be/26Al 年代、误差、地貌证据、古气候解释和主要不确定性。
```

### mineru-pdf-parser

Source: https://github.com/kesslerio/MinerU-PDF-parser-openclaw-skill

Local installed name:

```text
mineru-pdf-parser
```

Main use:

- Parse complex PDFs into machine-readable text/Markdown
- Improve extraction from papers with tables, figures, equations, and multi-column layouts
- Serve as a preprocessing step before detailed literature extraction

Recommended workflow:

```text
先用 mineru-pdf-parser 把 PDF 转成结构化 Markdown，再用 extract_from_pdfs 提取文献证据表。
```

## Suggested Output Schema For Quaternary Research

Use this schema when building a long-term literature database:

```text
basic_info:
  title
  authors
  year
  journal
  doi

study_area:
  region
  coordinates
  elevation
  geomorphic_setting

research_question:
  main_question
  knowledge_gap

methods:
  dating_method
  nuclide
  sample_type
  sampling_position
  lab_method
  production_rate_model
  correction_assumptions

chronology:
  ages
  uncertainties
  inheritance_discussion
  erosion_correction
  outlier_handling

geomorphic_evidence:
  landforms
  stratigraphy
  sedimentology
  remote_sensing_evidence

interpretation:
  glacial_stage
  paleoclimate_implication
  landscape_evolution

limitations:
  uncertainty_sources
  weak_evidence
  assumptions

usable_for:
  review_topic
  manuscript_section
  evidence_chain
```

## Accuracy Rules

- Do not invent missing fields.
- Mark uncertain extraction as `uncertain`.
- Keep original quoted values for ages, units, uncertainties, and coordinates.
- Preserve page/table/figure references when available.
- Separate the author's conclusion from the extractor's inference.
