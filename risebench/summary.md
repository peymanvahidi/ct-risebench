# Croissant Tasks Report: RISEBench

## Overview
- **Date**: 2026-04-29
- **Paper**: "Envisioning Beyond the Pixels: Benchmarking Reasoning-Informed Visual Editing" — Xiangyu Zhao, Peiyuan Zhang, Kexian Tang, Xiaorong Zhu, Hao Li, Wenhao Chai, Zicheng Zhang, Renqiu Xia, Guangtao Zhai, Junchi Yan, Hua Yang, Xue Yang, Haodong Duan. 39th NeurIPS 2025 Track on Datasets and Benchmarks.
- **PDF**: ./paper.pdf
- **Paper URL**: (not provided — no arXiv ID found in paper)
- **Dataset URL**: https://github.com/PhoenixZ810/RISEBench
- **@id base**: `https://github.com/PhoenixZ810/RISEBench`

## Files emitted
| File | Type | Size |
|------|------|------|
| problem.jsonld | TaskProblem | 6262 bytes |
| solutions/gpt-image-1.jsonld | TaskSolution | 8554 bytes |
| solutions/gemini-2-flash-exp.jsonld | TaskSolution | 8419 bytes |
| solutions/gemini-2-flash-pre.jsonld | TaskSolution | 8338 bytes |
| solutions/bagel.jsonld | TaskSolution | 7514 bytes |
| solutions/step1x-edit.jsonld | TaskSolution | 7718 bytes |
| solutions/omnigen.jsonld | TaskSolution | 7564 bytes |
| solutions/emu2.jsonld | TaskSolution | 7450 bytes |
| solutions/hidream-edit.jsonld | TaskSolution | 8085 bytes |
| solutions/flux1-canny.jsonld | TaskSolution | 7917 bytes |

## TaskProblem extraction

### High-confidence fields (explicitly stated)
| Field | Value | Paper section |
|-------|-------|---------------|
| name | RISEBench (Reasoning-Informed viSual Editing Benchmark) | Abstract, §1 |
| description | Benchmark for evaluating reasoning-informed visual editing of images across 4 reasoning categories | Abstract |
| input schema | input_image (anyURI) + instruction (string) per sample | §3.1 |
| output schema | edited_image (anyURI) — the generated/edited output image | §3 |
| metrics | Accuracy, Instruction Reasoning, Appearance Consistency, Visual Plausibility | §3.2 |
| subtasks | Temporal Reasoning (85 samples), Causal Reasoning (90), Spatial Reasoning (100), Logical Reasoning (85) | §3.1, Figure 3 |
| total samples | 360 manually curated, human-annotated | §3.1 |
| judge model | GPT-4.1 (LMM-as-a-Judge) | §4.1 |

### Inferred fields (medium confidence)
| Field | Value | Rationale |
|-------|-------|-----------|
| input dataset @id | https://github.com/PhoenixZ810/RISEBench/tree/main/data | Derived from dataset_url parameter; actual subdirectory not confirmed |
| Accuracy definition | % of samples scoring 5 on ALL applicable dimensions | Paper says "successfully solved only if it achieves scores of 5 on the three metrics" — normalized to percentage |
| evaluation scope for Logical | No Visual Plausibility; binary Appearance Consistency | Paper §3.2 states VP "only applies to tasks involving temporal, causal, or spatial reasoning" |

### Skipped (paper was silent)
| Field | Reason |
|-------|--------|
| arXiv / DOI URL | Not mentioned anywhere in the paper or abstract |
| Model hyperparameters (temperature, top-p) | Paper only states outputs obtained via "official API service"; no specific HP disclosed |
| Scoring rubric details | Appendix H referenced but not included in provided PDF pages |
| Dimension average scores (Fig 5) | Read from bar chart — values noted in text but per-subtask breakdown not in a table |

## Solutions extracted

| Model | Access | Hyperparameters | Overall Acc | Temporal | Causal | Spatial | Logical |
|-------|--------|-----------------|-------------|----------|--------|---------|---------|
| GPT-image-1 | OpenAI official API | judge=GPT-4.1 | 28.9% | 34.1% | 32.2% | 37.0% | 10.6% |
| Gemini-2.0-Flash-Experimental | Google official API | judge=GPT-4.1 | 13.3% | 8.2% | 15.5% | 23.0% | 4.7% |
| Gemini-2.0-Flash-Preview | Google official API | judge=GPT-4.1 | 9.4% | 10.6% | 13.3% | 11.0% | 2.3% |
| BAGEL | open-source | judge=GPT-4.1 | 5.8% | 3.5% | 4.4% | 9.0% | 5.9% |
| Step1X-Edit | open-source | judge=GPT-4.1 | 1.9% | 0.0% | 2.2% | 2.0% | 3.5% |
| OmniGen | open-source | judge=GPT-4.1 | 0.8% | 1.2% | 1.0% | 0.0% | 1.2% |
| EMU2 | open-source | judge=GPT-4.1 | 0.5% | 1.2% | 1.1% | 0.0% | 0.0% |
| HiDream-Edit | proprietary API | judge=GPT-4.1 | 0.0% | 0.0% | 0.0% | 0.0% | 0.0% |
| FLUX.1-Canny | open-source | judge=GPT-4.1 | 0.0% | 0.0% | 0.0% | 0.0% | 0.0% |

## Validation results

| File | JSON | SHACL | Iterations | Remaining errors |
|------|------|-------|------------|------------------|
| problem.jsonld | PASS | PASS | 3 | — |
| solutions/gpt-image-1.jsonld | PASS | PASS | 2 | — |
| solutions/gemini-2-flash-exp.jsonld | PASS | PASS | 2 | — |
| solutions/gemini-2-flash-pre.jsonld | PASS | PASS | 2 | — |
| solutions/bagel.jsonld | PASS | PASS | 2 | — |
| solutions/step1x-edit.jsonld | PASS | PASS | 2 | — |
| solutions/omnigen.jsonld | PASS | PASS | 2 | — |
| solutions/emu2.jsonld | PASS | PASS | 2 | — |
| solutions/hidream-edit.jsonld | PASS | PASS | 2 | — |
| solutions/flux1-canny.jsonld | PASS | PASS | 2 | — |

**Shapes file fix required**: The upstream `croissant-tasks-shapes.ttl` (PR #1017 commit 02b8749) contained two invalid SHACL patterns that break pyshacl:
1. `sh:property [sh:or (...)]` without `sh:path` in `TaskProblemShape` — fixed by converting to `sh:or [sh:property [...]]` at node shape level
2. `sh:qualifiedMinCount 1` without `sh:qualifiedValueShape` in `EvaluationTaskShape.evaluatedSolution` — fixed by replacing with `sh:minCount 1`

These were local fixes to the downloaded shapes file only.

## Limitations / caveats
- No arXiv/DOI URL found in the paper; `@id` base derived from GitHub URL per skill fallback guidance
- Model hyperparameters (temperature, top-p, max tokens) not reported in the paper; only the evaluation judge (GPT-4.1) is documented
- Accuracy values are percentages from Table 1 (LMM-as-a-Judge); human evaluation results (Table 2 / MAE scores) not represented as they are correlation metrics rather than per-model accuracy
- Logical Reasoning has different evaluation behavior (no VP metric, binary AC) — captured in subtask description but not as separate EvaluationSpec per subtask; a human should verify this correctly propagates
- The paper references Appendix H for detailed judge prompts and configurations, which was not included in the analyzed PDF pages
- Figure 5 average dimension scores (Instruction Reasoning, Appearance Consistency, Visual Plausibility on ~20–95 scale) not included in EvaluationResults; only primary accuracy metric from Table 1 is represented
