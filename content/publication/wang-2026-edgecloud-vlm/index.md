---
title: "Evaluating Vision Encoder Quantization for Edge-Cloud VLMs: Where Evaluation Breaks When Moving from Development to Deployment"
authors:
- admin
date: "2026-08-26T00:00:00Z"

publishDate: "2026-08-26T00:00:00Z"

publication_types: [Preprint]

publication: "*Zenodo preprint*"
publication_short: "*Zenodo preprint*"

abstract: |-
  <p style="text-align: justify;">
  Edge-cloud collaborative vision-language-model systems comprise a vision encoder on the edge for on-device analysis and an on-cloud language model for further reasoning. Since that encoder runs on a resource-limited device, its quantization is evaluated in two environments: development, where configurations can be iterated quickly, and deployment, where compiler support and computation bound what can run. This work asks how far an evaluation can be trusted as a configuration moves between the two. On a Qwen3-VL-2B-based edge-cloud system for face verification and long-term monitoring, across configurations of weight precision, activation precision and quantization scheme, with a GPU as development and Qualcomm AI Hub as deployment, we examine the evaluation pipeline at three points: the on-edge task-agnostic embedding, the downstream heads and the on-cloud reasoning. We first find the space of possible configurations is severely bounded by what the target admits, as 7 of 11 combinations cannot be executed on device, and for the 4 that can, development and deployment disagree on what quantization costs. Then, across the three points, the conflict between metrics at different stages leaves the applicable measurements highly dependent on the application scenario, with no single metric that holds throughout. The failure modes encountered along the way are collected into a catalog of 4 categories, each paired with the wrong conclusion it invites. The full catalog and the complete measurement set are released at <a href="https://github.com/WangWeiCheng-TJ/Evaluating-Quantization-for-VLMs">https://github.com/WangWeiCheng-TJ/Evaluating-Quantization-for-VLMs</a>
  </p>

summary: "Quantizing a VLM vision encoder for a Qualcomm QCS8550 NPU. Eleven configurations were evaluated on GPU; four execute on target. The finding is less about what quantization costs than about which measurements survive the move from development to deployment."

featured: true
page_type: publication

tags:
  - "Quantization"
  - "Vision-Language Models"
  - "Edge-Cloud Architecture"
  - "On-Device Deployment"
  - "Model Compression"
  - "Featured"

# Google Scholar meta tags (layouts/partials/hooks/head-end/scholar-citation.html).
# DOI kept here, not in `doi`, so the page shows no button leading to Zenodo.
scholar_pdf: "wang2026-edge-cloud-vlm-quantization-zenodo-preprint.pdf"
scholar_doi: "10.5281/zenodo.22147149"

# Links
url_pdf: "publication/wang-2026-edgecloud-vlm/wang2026-edge-cloud-vlm-quantization-zenodo-preprint.pdf"
url_code: "https://github.com/WangWeiCheng-TJ/Evaluating-Quantization-for-VLMs"
url_dataset: ''
url_poster: ''
url_project: "../../project-research/edgecloudvlm/"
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
