# LEAF: A Lightweight Language-Enhanced Model for Forestry Analysis in Remote Sensing Imagery

**Official PyTorch Implementation & DForest-VL Dataset**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Dataset](https://img.shields.io/badge/Dataset-DForest--VL-blue.svg)](https://huggingface.co/) *(Data link coming soon)*

## 📄 Abstract
Effective monitoring of deforestation requires accurate interpretation of satellite imagery, where domain expertise and computational efficiency are critical. General-purpose vision language models (VLMs) perform well on natural images but struggle in remote sensing (RS), where spatial structure and fine-grained anthropogenic cues (e.g., artisanal mining, selective logging) are underrepresented in web-scale corpora. We introduce LEAF (Language-Efficient Analysis of Forestry), a lightweight, instruction-tuned small-scale vision language model (SVLM) fine-tuned on our proposed DForest-VL dataset, containing 1,500 image-text conversational pairs, spanning image-, region-, and grounded-level tasks. Our SVLM achieves strong multilabel classification (Recall = 0.93, F1 = 0.92, Hamming Loss = 0.048), outperforming alternative pairings in ablations and matching or surpassing supervised vision backbones trained on the full dataset. On deforestation-specific categories, LEAF attains the lowest average Hamming Loss (0.038) across methods, with salient gains for dispersed patterns such as selective logging. Qualitative analysis on remote sensing visual question-answering (RS-VQA) further shows reduced hallucination, mislocalization, and generic responses relative to large VLMs (e.g., LLaVA, GeoChat, GPT-4). With a sub-3B parameter footprint and single-GPU training, LEAF lowers the barrier for deployable, domain-specific VLMs. These results highlight the data efficiency, accuracy, and practical utility of targeted instruction tuning for real-world deforestation monitoring.

## 🚧 Code and Data Availability
This repository currently serves as the placeholder for the official implementation of the paper submitted to **IEEE J-STARS**. 

* **Code:** The full training and evaluation scripts (SigLIP-2 + Phi-2 + AdaLoRA) are currently undergoing final cleanup and documentation. They will be pushed to this repository immediately upon the acceptance of the paper.
* **Dataset:** The **DForest-VL** dataset will be hosted on HuggingFace Datasets under the **CC-BY 4.0** license. The direct link will be added here upon publication.

## 📅 Release Timeline
* **Full Code & Data Release:** The repository is currently initialized with documentation and license files; the full code
artifacts and dataset will be publicly available immediately upon acceptance to ensure version control
stability. (Estimated Q1 2026)
