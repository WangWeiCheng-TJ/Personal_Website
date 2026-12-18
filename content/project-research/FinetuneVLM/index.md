---
title: "Finetune VLM: Replacing the Visual Front-End for Industrial Defect Inspection"
date: 2026-12-18
draft: false
tags:
  - Vision-Language Models
  - Fine-Tuning
  - Industrial Inspection
  - Anomaly Detection
  - Open-Set Recognition
  - DINOv2
featured: true
page_type: projects

# Google Scholar meta tags, read from the publication page (layouts/partials/hooks/head-end/scholar-citation.html)
scholar_paper: "/publication/wang-2026-replacing-frontend-vlm"

summary: Isolating the visual front-end from the language model of Qwen2.5-VL-3B on industrial defect inspection. LoRA on the language model recovers defect detection, but defect-type identification is limited by the native visual tokens. Replacing them with a frozen DINOv2 front-end raises defect-type accuracy by 62% with 28× fewer front-end GFLOPs.
---
<div style="text-align: justify;">

> **How Far Does Replacing the Visual Front-End Take a VLM? A Case Study in Industrial Defect Inspection.** *Preprint, 2026.* [PDF](../../publication/wang-2026-replacing-frontend-vlm/wang2026-replacing-visual-front-end-vlm-preprint.pdf)

General-purpose vision-language models (VLMs) often underperform on industrial inspection, and fine-tuning the whole model does not show which part is to blame. We propose an isolate-replace-align protocol. It tests the language model (LM) and the visual front-end separately, replaces the part that limits the task and aligns the new front-end to the same LM. We apply it to Qwen2.5-VL-3B on the DS-MVTec subset of MMAD (15 objects, 86 *category/defect* labels).

## Main results

- Adapting only the LM with LoRA recovers defect detection (binary balanced accuracy +56%), but the adapted model still misses the exact defect type on more than half of the defective images.
- A linear probe on the native visual tokens identifies more defect types than the adapted LM does. A frozen DINOv2 probe outperforms the native one on every detection and identification metric with a 7.7× smaller front-end, so the visual tokens are the larger bottleneck.
- Replacing the native front-end with frozen DINOv2 behind the same LM raises defect-type accuracy by 62% over native + LoRA at 224px, with 7× fewer front-end parameters and 28× fewer GFLOPs. At 518px the gain reaches 69% at 4.4× fewer GFLOPs.
- The replacement depends on Stage 1 alignment against the LM's word embeddings. Without it, the cross-attention projector maps different images to nearly the same tokens. Once the projector is aligned, LM LoRA adds no further identification gain.
- The swap indicator measures how much the answer likelihood drops when the image is swapped for another image of the same object. It needs only forward passes, flags collapsed runs whose validation NLL looks normal and correlates with 86-way macro-F1 at Spearman ρ = 0.855 across 11 stitched runs. A label-free variant reaches 0.77.
- On defect types held out of training, the grafted VLM detects and describes new structural defects but labels them as seen defect types. A hierarchical workflow with a DINOv2 probe, human review of disagreements and three-example onboarding reduces missed unseen defects by about 70% and raises exact naming of new types from 0% to 43.5%.
- Two gaps remain. The grafted VLM reads its visual tokens as a flat 1D sequence and trails native + LoRA by 6.7-8.7% on MCQ Defect Localization. It also misses logical anomalies 2.1× as often as the probe.

![Swapping the visual front-end behind the same LM](swap_vision.png)

*Every system behind the same Qwen2.5-VL-3B LM on four tasks. Each panel plots the multiple-choice readout (x) against a free-form readout of the same task (y). Orange squares are the native front-end and blue circles DINOv2, and dashed lines mark the random baselines.*

---

**Paper:** [preprint (PDF)](../../publication/wang-2026-replacing-frontend-vlm/wang2026-replacing-visual-front-end-vlm-preprint.pdf)

**Code, configs and the unseen-defect protocol:** [github.com/WangWeiCheng-TJ/Finetune_VLM](https://github.com/WangWeiCheng-TJ/Finetune_VLM)

**Archived and citable:** [doi.org/10.5281/zenodo.25393651](https://doi.org/10.5281/zenodo.25393651)

</div>
<!--more-->
