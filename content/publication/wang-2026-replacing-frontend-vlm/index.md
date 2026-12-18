---
title: "How Far Does Replacing the Visual Front-End Take a VLM? A Case Study in Industrial Defect Inspection"
authors:
- admin
date: "2026-12-18T00:00:00Z"

publishDate: "2026-12-18T00:00:00Z"

publication_types: [Preprint]

publication: "*Zenodo preprint*"
publication_short: "*Zenodo preprint*"

abstract: |-
  <p style="text-align: justify;">
  General-purpose vision-language models (VLMs) often underperform on industrial inspection, partly due to their training data. Instead of fine-tuning the whole VLM, we propose an isolate-replace-align protocol to identify and replace the limiting component. On Qwen2.5-VL-3B and DS-MVTec, we isolate the visual front-end from the language model (LM) and find that adapting only the LM with LoRA recovers defect detection. Fine-grained defect-type identification, however, remains limited by the native visual tokens. We thus replace the native encoder with a frozen, self-supervised DINOv2 front-end, which keeps the defect details these tokens lose, and connect it to the same LM via a two-stage cross-attention resampler, forming a grafted VLM (VLM<sub>DINOv2</sub>). At 224px, it raises defect-type accuracy from 0.455 (native + LoRA) to 0.737 with 7× fewer front-end parameters and 28× fewer GFLOPs, and to 0.770 at 518px with 4.4× fewer GFLOPs. Because validation NLL can stay unchanged after the LM stops reading the image, we introduce a forward-pass, task-agnostic swap indicator that flags such runs and reaches Spearman ρ = 0.855 with 86-way macro-F1 (ρ = 0.77 without labels). Finally, we stress-test VLM<sub>DINOv2</sub> on held-out structural and logical defect types. It detects and describes them but labels them as seen types. With a DINOv2 probe and three-example onboarding in a hierarchical open-set workflow, we reduce missed unseen defects from 10/256 to 3/256 (structural) and 17/85 to 5/85 (logical), route every false alarm to human review and raise exact naming of new types from 0% to 43.5%.
  </p>

summary: "Isolating the visual front-end from the language model of Qwen2.5-VL-3B on industrial defect inspection. LoRA on the language model recovers defect detection, but defect-type identification is limited by the native visual tokens. Replacing them with a frozen DINOv2 front-end raises defect-type accuracy by 62% with 28× fewer front-end GFLOPs."

featured: true
page_type: publication

tags:
  - "Vision-Language Models"
  - "Fine-Tuning"
  - "Industrial Inspection"
  - "Anomaly Detection"
  - "Open-Set Recognition"
  - "Featured"

# Google Scholar meta tags (layouts/partials/hooks/head-end/scholar-citation.html).
# DOI kept here, not in `doi`, so the page shows no button leading to Zenodo.
scholar_pdf: "wang2026-replacing-visual-front-end-vlm-preprint.pdf"
scholar_doi: "10.5281/zenodo.25393651"

# Links
url_pdf: "publication/wang-2026-replacing-frontend-vlm/wang2026-replacing-visual-front-end-vlm-preprint.pdf"
url_code: "https://github.com/WangWeiCheng-TJ/Finetune_VLM"
url_dataset: ''
url_poster: ''
url_project: "../../project-research/finetunevlm/"
url_slides: ''
url_source: ''
url_video: ''

image:
  caption: ''
  focal_point: ""
  preview_only: false

projects: []
slides: ""
---
