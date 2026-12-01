# Awesome Virtual Spatial Omics Generation

[![Visitors](https://visitor-badge.laobi.icu/badge?page_id=ZZhangsm.Awesome-Virtual-Spatial-Omics-Generation)](https://github.com/ZZhangsm/Awesome-Virtual-Spatial-Omics-Generation)
[![GitHub](https://img.shields.io/github/stars/ZZhangsm/Awesome-Virtual-Spatial-Omics-Generation?style=social)](https://github.com/ZZhangsm/Awesome-Virtual-Spatial-Omics-Generation)
[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

## Overview

![Overview](overview-1.png)


A curated collection of works on translating hematoxylin and eosin (H&E) stained histopathology images into **virtual spatial omics**.  
This repository includes **papers, code, and datasets**, and focuses exclusively on **generative translation from routine H&E images to spatially resolved molecular profiles** — including spatial transcriptomics, spatial proteomics, and molecular biomarkers.

---



## 📌 Introduction

Virtual spatial omics refers to the computational generation of spatially resolved molecular profiles — such as gene expression, protein abundance, and molecular biomarkers — directly from routinely stained histopathology images.  
While H&E staining is one of the most common and cost-effective histopathology techniques, spatial omics assays remain costly and not widely accessible.  
Recent advances in machine learning and generative modeling now enable H&E-to-spatial-omics translation, bridging the gap between routine pathology and spatially resolved molecular profiling.  

This repository aims to collect and organize resources in this direction to facilitate research and applications.

## 📋 Table of Contents

- [📚 Papers](#-papers)
  - [Protocol, Benchmark and Survey](#protocol-benchmark-and-survey)
  - [H&E To Spatial Transcriptomics](#he-to-spatial-transcriptomics)
    - [2026](#-2026)
    - [2025](#-2025)
    - [2024](#-2024)
    - [2023 and Earlier](#-2023-and-earlier)
  - [H&E Enhanced Spatial Transcriptomics](#he-enhanced-spatial-transcriptomics)
    - [2026](#-2026-1)
    - [2025 and Earlier](#-2025-and-earlier)
  - [H&E To Spatial Proteomics](#he-to-spatial-proteomics)
  - [H&E To Biomarker](#he-to-biomarker)
  - [H&E To Others](#he-to-others)
  - [RNA To WSI](#rna-to-wsi)
  - [Spatial Multi-Omics Translation](#spatial-multi-omics-translation)
- [🤝 Contributing](#-contributing)
- [📧 Contact](#-contact)
- [🙏 Acknowledgments](#-acknowledgments)



## 📚 Papers



### Protocol, Benchmark and Survey

#### Survey

| Year | Title                                                                                                         | Venue               | Paper                                                      |
| ---- | ------------------------------------------------------------------------------------------------------------- | ------------------- | ---------------------------------------------------------- |
| 2026 | Advances in predicting omics profiles from imaging data                                                       | Brief. Bioinform.   | [Link](https://doi.org/10.1093/bib/bbag090)                |
| 2026 | Computational analysis in spatial transcriptomics: methods and perspectives                                   | Brief. Bioinform.   | [Link](https://doi.org/10.1093/bib/bbag417)                |
| 2026 | Computational methods for spatial multi-omics integration                                                     | Biotechnol. Adv.    | [Link](https://doi.org/10.1016/j.biotechadv.2026.108807)   |
| 2026 | Predicting spatial transcriptomics from histology images: Progress, challenges, and directions                | EXO                 | [Link](https://doi.org/10.70401/EXO.2026.0020)             |
| 2026 | A comprehensive survey of computer vision methods for spatial transcriptomics                                 | Brief. Bioinform.   | [Link](https://doi.org/10.1093/bib/bbag255)                |
| 2026 | Histopathology-centered computational evolution of spatial omics: integration, mapping, and foundation models | Brief. Bioinform.   | [Link](https://doi.org/10.1093/bib/bbag387)                |
| 2025 | Combining spatial transcriptomics with tissue morphology                                                      | Nat. Commun.        | [Link](https://www.nature.com/articles/s41467-025-58989-8) |
| 2025 | Generative Models in Computational Pathology: A Comprehensive Survey on Methods, Applications, and Challenges | arXiv               | [Link](https://arxiv.org/abs/2505.10993)                   |
| 2024 | Linking transcriptome and morphology in bone cells at cellular resolution with generative AI                  | J. Bone Miner. Res. | [Link](https://doi.org/10.1093/jbmr/zjae151)               |

#### Benchmark and Dataset

| Year | Title | Venue | Paper | Code |
| ---- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----- |
| 2026 | Octave: Scale-Resolved Evaluation of Spatial Gene Expression Prediction from Histology | bioRxiv | [Link](https://doi.org/10.64898/2026.09.25.754484) |[link](https://github.com/QSong-github/OCTAVE) |
| 2026 | Independent benchmark of H\&E-based gene expression prediction in skin | bioRxiv | [Link](https://doi.org/10.64898/2026.09.07.749926) | - |
| 2026 | STP-BENCH: A Unified Systematic Benchmark for Virtual Spatial Transcriptomics from Histopathology Images | arXiv | [Link](https://arxiv.org/abs/2609.05956) | [link](https://github.com/NEXGEM/STP-Bench) |
| 2026 | Benchmarking the translational potential of spatial gene expression prediction from histology | Nat. Commun. | [Link](https://www.nature.com/articles/s41467-025-56618-y) |  [link](https://github.com/SydneyBioX/HEtoSGEBench)  |
| 2026 | CellPlex: Benchmarking Single-Cell Spatial Proteomics Prediction from H&E | arXiv | [Link](https://arxiv.org/html/2611.02506v1) |  [link](https://github.com/zjgao02/CellPlex)  |
| 2026 | [KPMP virtual spatial transcriptomics atlas](https://huggingface.co/datasets/ratschlab/KPMP_virtual_spatial_transcriptomics_atlas) | medRxiv | [Link](https://www.medrxiv.org/content/10.64898/2026.11.17.26368273v1) | [link](https://github.com/ratschlab/DeepSpotM) |
| 2026 | [KPMP Xenium virtual spatial transcriptomics](https://huggingface.co/datasets/ratschlab/KPMP_Xenium_virtual_spatial_transcriptomics) | medRxiv | [Link](https://www.medrxiv.org/content/10.64898/2026.11.17.26368273v1) | [link](https://github.com/ratschlab/DeepSpotM) |
| 2025 | A Large-Scale Benchmark of Cross-Modal Learning for Histology and Gene Expression in Spatial Transcriptomics | ICCV Workshop | [Link](https://openaccess.thecvf.com/content/ICCV2025W/CVAMD/html/Gindra_A_Large-Scale_Benchmark_of_Cross-Modal_Learning_for_Histology_and_Gene_ICCVW_2025_paper.html) | - |
| 2024 | An initial game-theoretic assessment of enhanced tissue preparation and imaging protocols for improved deep learning inference of spatial transcriptomics | Brief. Bioinform. | [Link](https://doi.org/10.1093/bib/bbae476) | - |
| 2024 | HEST-1k: A dataset for spatial transcriptomics and histology image analysis | NeurIPS | [Link](https://doi.org/10.52202/079017-1704) |  [link](https://github.com/mahmoodlab/HEST)) |
| 2024 | STimage-1K4M: A histopathology image-gene expression dataset for spatial transcriptomics | NeurIPS | [Link](https://doi.org/10.52202/079017-1129) | [link](https://github.com/JiawenChenn/STimage-1K4M) |

#### Protocol

| Year | Title                                                                                                                 | Venue        | Paper                                                      |
| ---- | --------------------------------------------------------------------------------------------------------------------- | ------------ | ---------------------------------------------------------- |
| 2024 | From whole-slide image to biomarker prediction: end-to-end weakly supervised deep learning in computational pathology | Nat. Protoc. | [Link](https://www.nature.com/articles/s41596-024-01047-2) |

---

### H&E To Spatial Multi-omics

| Year | Title | Venue | Method     | Paper | Code |
| ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------ | ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| 2026 | **Toward Computationally Complete Spatial Omics** | bioRxiv | COSIE | [link](https://www.biorxiv.org/content/10.64898/2026.03.03.709303v1.full) |  [link](https://cosie.readthedocs.io/en/latest/) |


---

### H&E To Spatial Transcriptomics

#### 🟪 2026


| Year | Title | Venue | Method     | Paper | Code |
| ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------ | ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| 2026 | **AI-enabled reconstruction of 3D spatial multi-omics at single-cell resolution**                                                            | bioRxiv           | Histo3D-MO              | [link](https://doi.org/10.64898/2026.07.09.737490)     | [link](https://github.com/ZacharyWang-007/Histo3D-MO)                                             |
| 2026 | **Reconstructing True 3D Spatial Omics at Single-Cell Resolution** | bioRxiv | DeepSpatial | [link](https://www.biorxiv.org/content/10.64898/2026.04.28.721395v1) |  [link](https://github.com/yyh030806/DeepSpatial) |
| 2026 | **Confidence-guided spatial gene expression inference for reliability-aware prognostic analysis from histology** | bioRxiv | REGAIN | [link](https://www.biorxiv.org/content/10.64898/2026.11.23.768521v1)     | [link](https://github.com/Bxinyi2025/REGAIN)                                             |
| 2026 | **Multiscale confidence quantification for virtual spatial transcriptomics with UTOPIA** | bioRxiv | UTOPIA | [link](https://www.biorxiv.org/content/10.64898/2026.03.01.708850v1) |  [link](https://github.com/kaitianjin/UTOPIA) |
| 2026 | **SciCore-Omics: a tri-modal foundation model unifying histology, spatial transcriptomics and language for spatial biology** | bioRxiv | SciCore-Omics | [link](https://www.biorxiv.org/content/10.64898/2026.05.30.728937v2.full.pdf+html) |  [link](https://github.com/OpenBMB/Scicore-Omics) |
| 2026 | **Alpha Spatial: Language-guided prediction of single-cell spatial gene expression from histology** | bioRxiv           | Alpha Spatial  | [link](https://www.biorxiv.org/content/10.64898/2026.10.08.756444v1)     | [link](https://github.com/xiyangwhu/Alpha-Spatial)                                             |
| 2026 | **HINGE: Adapting a Pre-trained Single-Cell Foundation Model to Spatial Gene Expression Generation from Histology Images** | CVPR | HINGE | [link](https://arxiv.org/abs/2603.19766) | [link](https://github.com/donghaifang/HINGE) |
| 2026 | **Cell-Type Prototype-Informed Neural Network for Gene Expression Estimation from Pathology Images** | CVPR | CPNN | [link](https://openaccess.thecvf.com/content/CVPR2026/html/Nishimura_Cell-Type_Prototype-Informed_Neural_Network_for_Gene_Expression_Estimation_from_Pathology_CVPR_2026_paper.html) | [link](https://github.com/naivete5656/CPNN) |
| 2026 | **CELLO: Towards Scalable Context-Aware Single-Cell Spatial Transcriptomics Prediction from Histology Images** | NeurIPS | CELLO | [link](https://arxiv.org/abs/2609.36429) | [link](https://github.com/zjgao02/CELLO) |
| 2026 | **CorrFlow: Correlation-Guided Flow Matching with Annealed Masking for Spatial Transcriptomics Generation** | arXiv | CorrFlow | [link](https://arxiv.org/abs/2609.22187) | - |
| 2026 | **HisDiff: Hierarchical Diffusion Modeling for Spatial Gene Expression Prediction from Histology Images** | Pattern Recognition | HisDiff | [link](https://doi.org/10.1016/j.patcog.2026.114981) | [link](https://github.com/wenwenmin/HisDiff) |
| 2026 | **SPATIA: Multimodal Model for Prediction and Generation of Spatial Cell Phenotypes** | ICML | SPATIA | [link](https://arxiv.org/abs/2507.04704) | [link](https://github.com/mims-harvard/SPATIA/tree/main) |
| 2026 | **HiST: A Hierarchical Sparse Transformer for Cross-Modal Spatial Transcriptomics Modeling** | arXiv | HiST | [link](https://arxiv.org/abs/2606.14251) | [link](https://github.com/wwyi1828/HiST) |
| 2026 | **HistoPrism: Unlocking Functional Pathway Analysis from Pan-Cancer Histology via Gene Expression Prediction** | ICLR | HistoPrism | [link](https://arxiv.org/abs/2601.21560) | [link](https://github.com/susuhu/HistoPrism) |
| 2026 | **Is H&E Image-to-Spatial Transcriptomics Simpler Than It Looks?** | arXiv | CGL | [link](https://arxiv.org/abs/2609.32857) | - |
| 2026 | **Preserving DEG Rankings for Gene Discovery in Histology-Based Spatial Gene Expression Prediction** | NeurIPS | IDER | [link](https://arxiv.org/abs/2609.33928) | - |
| 2026 | **GeneRAG: A Retrieval-Augmented Framework for Spatially Resolved Gene Expression Prediction** | MICCAI | GeneRAG | [link](https://doi.org/10.1007/978-3-032-38470-6_48) | [link](https://github.com/HyeongSubKim/GeneRAG) |
| 2026 | **Cancer-Type-Agnostic Pan-Cancer Gene Expression Prediction from Histopathological Images** | MICCAI | PIGP | [link](https://doi.org/10.1007/978-3-032-38470-6_39) |  [link](https://github.com/oceanflyfly/PIGP) |
| 2026 | **Multi-Scale Mapping of Gene Expression from Whole-Slide Images for Identifying Phenotype-Associated Subpopulations** | Adv. Sci. | BiSCALE | [link](https://doi.org/10.1002/advs.202521151) |  [link](https://github.com/Hailong-Zheng/BiSCALE) |
| 2026 | **Trimodal, uncertainty-guided whole-slide framework for genome-scale spatial expression and image-only virtual perturbation in cancer cohorts** |  Genome Med.  | Coladan   | [link](https://link.springer.com/article/10.1186/s13073-026-01713-y) |  [link](https://github.com/99wzj/Coladan)  |
| 2026 | **CoxFormer enables spatial omics inference with multimodal generative modeling** | Nat. Commun. | CoxFormer   | [link](https://www.nature.com/articles/s41467-026-76404-8) |  [link](https://github.com/yyyancy/CoxFormer)  |
| 2026 | **Image2Gene: A Minimalist and Weakly-Supervised Framework for Morphology-Aligned Gene Expression Prediction From Histology Images** | IEEE JBHI | Image2Gene | [link](https://doi.org/10.1109/JBHI.2026.3691387) | - |
| 2026 | **HisCMCL: cross-modal contrastive learning with hierarchical multi-scale fusion for spatial expression prediction** | Bioinformatics | HisCMCL | [link](https://doi.org/10.1093/bioinformatics/btag342) | [link](https://github.com/wenwenmin/HisCMCL) |
| 2026 | **DUET: Dual-Paradigm Adaptive Expert Triage with Single-cell Inductive Prior for Spatial Transcriptomics Prediction** | arXiv | DUET | [link](https://arxiv.org/abs/2605.14104) | [link](https://github.com/Junchao-Zhu/DUET) |
| 2026 | **Path2ST: Hierarchical Cell-Tissue Grounded Cross-Modal Translation for Spatial Transcriptomics** | arXiv | Path2ST | [link](https://arxiv.org/abs/2608.14710) | [link](https://github.com/RuochenLiu23/Path2ST) |
| 2026 | **VOICE: A Vision-Omics Foundation Model Integrating Direct and Retrieval-Based Prediction of In-situ Single-Cell Gene Expression** | arXiv | VOICE | [link](https://arxiv.org/abs/2608.08366) | - |
| 2026 | **The Multimodal Pretraining Framework CarHE Predicts Spatial Transcriptomics in Tumors from Routine Pathology Images** | Cancer Res. | CarHE | [link](https://doi.org/10.1158/0008-5472.CAN-26-1480) | [link](https://github.com/Jwzouchenlab/CarHE)                  |
| 2026 | **Towards unified molecule-enhanced pathology image representation learning via integrating spatial transcriptomics** |   Pattern Recognition | UMPIRE | [link](https://www.sciencedirect.com/science/article/pii/S0031320325011215) |  [link](https://github.com/Hanminghao/Umpire) |
| 2026 | **DriftST: One-Step Generative Inference of Spatial Transcriptomics from H&E Histology** |   arXiv | DriftST | [link](https://arxiv.org/abs/2607.04740) |  [link](https://github.com/yyh030806/DriftST) |
| 2026 | **PSSD: Progressive Spatial-Semantic Decoupling for Flow-Based Gene Expression Prediction from Histology Images** |   Bioinformatics | PSSD | [link](https://doi.org/10.1093/bioinformatics/btag598) |  [link](https://github.com/ChyaZhang/PSSD) |
| 2026 | **Mixture-of-Residuals Meets LLM-Semantic Gene Conditioning: Interpretable Spatial Transcriptomic Prediction from H&E Image** |   KDD | MiraST | [link](https://dl.acm.org/doi/abs/10.1145/3770855.3819011) |  [link](https://github.com/ZhangLabGT/MiraST) |
| 2026 | **Asymmetric dual pathway fusion for histology driven spatial transcriptomic prediction** |   Sci. Rep. | AsymST | [link](https://www.nature.com/articles/s41598-026-63426-x) |  [link](https://github.com/181sxl/AsymST) |
| 2026 | **Gene Ontology-Guided Hierarchical Spatial Gene Expression Prediction from Histopathology Images** |  ACM MM | MSGR | [link](https://arxiv.org/pdf/2608.00405) |  [link](https://github.com/NozomiMizore/MSGR) |
| 2026 | **HistoGPA: A Context-Conditioned Gene-Prior Attention Framework for Histology-Based Spatial Gene Expression Prediction** | arXiv | HistoGPA      | [link](https://arxiv.org/abs/2607.24364) | - |
| 2026 | **Virtual spatial transcriptomics from histopathology enables prognostic and therapeutic response prediction in cancer**                                                                                   | bioRxiv | VISTA      | [link](https://www.biorxiv.org/content/10.64898/2026.08.04.742671v1) | - |
| 2026 | **Fusing Pixels and Genes: Spatially-Aware Learning in Computational Pathology**                                                                                   | ICLR                                 | STAMP      | [link](https://arxiv.org/abs/2602.13944)                                                                                                                                            | [link](https://github.com/Hanminghao/STAMP)                  |
| 2026 | **DeepSpot-M: a multimodal foundation model for transcriptome-wide virtual spatial transcriptomics from histology**                                                | medRxiv                              | DeepSpot-M | [link](https://www.medrxiv.org/content/10.64898/2026.06.19.26356060v1)                                                                                                              | [link](https://github.com/ratschlab/DeepSpotM)               |
| 2026 | **Virtual spatial transcriptomics links kidney histopathology to disease-associated molecular programs** | medRxiv | DeepSpot-M (kidney) | [link](https://www.medrxiv.org/content/10.64898/2026.11.17.26368273v1) | [link](https://github.com/ratschlab/projects2026-kidney-kpmp-analysis) |
| 2026 | **Contrastive and Adaptive Multi-modal Masked Autoencoder for Spatial Transcriptomics**                                                                            | arXiv                                | CAMMST     | [link](https://arxiv.org/pdf/2606.21156)                                                                                                                                            | [link](https://github.com/Kyyle2114/CAMMST)                  |
| 2026 | **STAG: Biologically guided spatial transcriptomics prediction via hypergraph learning**                                                                           | Med. Image Anal.               | STAG       | [link](https://www.sciencedirect.com/science/article/pii/S1361841526002756)                                                                                                         | [link](https://github.com/MCPathology/STAG)                  |
| 2026 | **DiffBulk: Enhancing Spatial Transcriptomic Prediction With Diffusion-Based Training**                                                                            | IEEE TMI | DiffBulk   | [link](https://ieeexplore.ieee.org/abstract/document/11498410)                                                                                                                      | [link](https://github.com/iMVR-PL/DiffBulk)                  |
| 2026 | **Integrating Histology with Spatial Molecular Programs Using a Multimodal Foundation Model**                                                                      | bioRxiv                              | SQUALL     | [link](https://doi.org/10.64898/2026.06.01.729028)                                                                                                                                  | [link](https://github.com/OswaldZhang/SQUALL-release)        |
| 2026 | **H2O: A Foundation Model Bridging Histopathology to Spatial Multi-Omics Profiling**                                                                               | bioRxiv                              | H2O        | [link](https://www.biorxiv.org/content/10.64898/2026.04.21.717342v1)                                                                                                                | [link](https://github.com/TencentAILabHealthcare/H2O)        |
| 2026 | **A Multimodal Foundation Model of Spatial Transcriptomics and Histology for Biological Discovery and Clinical Prediction**                                        | arXiv                                | STORM      | [link](https://arxiv.org/abs/2604.03630)                                                                                                                                            | [link](https://storm-web-demo.vercel.app/)                   |
| 2026 | **Predicting Spatial Transcriptomics from Histology Images via High-Order Multi-Cell Interaction Modeling**                                                        | CVPR                                 | MCToGene   | [link](https://openaccess.thecvf.com/content/CVPR2026/html/Sun_Predicting_Spatial_Transcriptomics_from_Histology_Images_via_High-Order_Multi-Cell_Interaction_CVPR_2026_paper.html) | - |
| 2026 | **HyperST: Hierarchical Hyperbolic Learning for Spatial Transcriptomics Prediction**                                                                               | CVPR                                 | HyperST    | [link](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhang_HyperST_Hierarchical_Hyperbolic_Learning_for_Spatial_Transcriptomics_Prediction_CVPR_2026_paper.pdf)             | [link](https://github.com/liesgame/HyperST/) |
| 2026 | **AI-predicted spatial transcriptomics unlocks breast cancer biomarkers from pathology** | Cell | Path2Space | [link](https://www.cell.com/cell/fulltext/S0092-8674(26)00458-7) | [link](https://zenodo.org/records/14729336) |
| 2026 | **Pan-cancer virtual spatial transcriptomics from routine histology with Phoenix** | bioRxiv | Phoenix    | [link](https://www.biorxiv.org/content/10.64898/2026.04.25.720812v1) | [link](https://github.com/peng-lab/phoenix) |
| 2026 | **Predicting Gene Expression in Spatially Resolved Transcriptomics Across Samples Through Probabilistic Fusion of Hierarchical Histology and Spatial Information** | CVPR | STevs      | [link](https://openaccess.thecvf.com/content/CVPR2026F/html/Liu_Predicting_Gene_Expression_in_Spatially_Resolved_Transcriptomics_Across_Samples_Through_CVPRF_2026_paper.html)      | - |
| 2026 | **GenAR: Next-Scale Autoregressive Generation for Spatial Gene Expression Prediction**                                                                  | Med. Image Anal.              | GenAR         | [link](https://doi.org/10.1016/j.media.2026.104232) | [link](https://github.com/oyjr/genar)                          |
| 2026 | **FEAST: Fully Connected Expressive Attention for Spatial Transcriptomics**                                                                                        | CVPR                                 | FEAST      | [link](https://arxiv.org/abs/2603.25247)                                                                                                                                            | [link](https://github.com/starforTJ/)                        |
| 2026 | **FLAG: Foundation model representation with Latent diffusion Alignment via Graph for spatial gene expression prediction**                                          | ICML                                 | FLAG       | [link](https://arxiv.org/abs/2605.18055)                                                                                                                                            | [link](https://github.com/darkflash03/FLAG/)                 |
| 2026 | **HEXST: Hexagonal Shifted-Window Transformer for Spatial Transcriptomics Gene Expression Prediction** | ICML | HEXST       | [link](https://proceedings.mlr.press/v306/byeon26a.html) | -                 |
| 2026 | **MoLF: Mixture-of-Latent-Flow for Pan-Cancer Spatial Gene Expression Prediction from Histology**                                                                  | arXiv                                | MoLF       | [link](https://arxiv.org/abs/2602.02282)                                                                                                                                            | [link](https://susuhu.github.io/MoLF/)                       |
| 2026 | **HiST: Histological Images Reconstruct Tumor Spatial Transcriptomics via MultiScale Fusion Deep Learning**                                                        | Adv. Sci.                            | HiST       | [link](https://advanced.onlinelibrary.wiley.com/doi/10.1002/advs.202514351?af=R)                                                                                                    | [link](https://github.com/Yelab2020/HiST)                    |
| 2026 | **Robust and interpretable prediction of gene markers and cell types from spatial transcriptomics data**                                                           | Nat. Commun.                         | STimage    | [link](https://www.nature.com/articles/s41467-026-68487-0)                                                                                                                          | [link](https://github.com/BiomedicalMachineLearning/STimage) |
| 2026 | **sCellST predicts single-cell gene expression from H&E images**                                                                                                   | Nat. Commun.                         | sCellST    | [link](https://doi.org/10.1038/s41467-025-67965-1)                                                                                                                                  | [link](https://github.com/loicchadoutaud/sCellST)            |
| 2026 | **ResSAT: enhancing spatial transcriptomics prediction from H&E-stained histology images with an interactive spot transformer** | Genome Biol. | ResSAT | [link](https://doi.org/10.1186/s13059-026-04168-x) | - |
| 2026 | **RankByGene: gene-guided histopathology representation learning through cross-modal ranking consistency** | IEEE TMI | RankByGene | [link](https://doi.org/10.1109/TMI.2026.3725898) | [link](https://github.com/winston52/RankByGene) |
| 2026 | **PH2ST: prompt-guided hypergraph learning for spatial transcriptomics prediction in whole slide images** | Med. Image Anal. | PH2ST | [link](https://doi.org/10.1016/j.media.2026.104008) | [link](https://github.com/NIUYI0511/PH2ST) |
| 2026 | **Systematically decoding pathological morphologies and molecular profiles with unified multimodal embedding** | Nat. Methods      | Multi-Embed | [link](https://doi.org/10.1038/s41592-026-03070-5)     |  [link](https://github.com/Epoch1128/Multi-Embed/)                                              |
| 2026 | **HESpotEx: a dual-stream deep learning framework for spot-level gene expression prediction from histological images**                       | Nat. Comput. Sci. | HESpotEx       | [link](https://doi.org/10.1038/s43588-026-00992-0)     | [link](https://github.com/wwYinYin/HESpotEx)        |
| 2026 | **Hist2Cell: Deciphering fine-grained cellular architectures from histology images**                                                         | Cell Genomics     | Hist2Cell      | [link](https://doi.org/10.1016/j.xgen.2025.101137)     | [link](https://github.com/Weiqin-Zhao/Hist2Cell)    |
| 2026 | **Morpho-FM: spatial molecular reconstruction from routine H\&E histology using transcriptomic foundation-model priors**                     | bioRxiv           | Morpho-FM      | [link](https://doi.org/10.64898/2026.06.15.732498)     | [link](https://github.com/StickTaTa/Morpho-FM)      |
| 2026 | **Pixel2Gene enables histology-guided reconstruction and prediction of spatial gene expression**                                             | bioRxiv           | Pixel2Gene     | [link](https://doi.org/10.64898/2026.02.21.707168)     | [link](https://github.com/yaosicong1999/Pixel2Gene) |
| 2026 | **RECON infers regions of interest from H\&E images and reconstructs whole-slide molecular profiles at single-cell resolution**              | bioRxiv           | RECON          | [link](https://doi.org/10.64898/2026.08.25.747122)     | -                                                   |
| 2026 | **privateST: a feasible framework for privacy-preserving spatial transcriptomics prediction from histopathology images**                     | Sci. Rep.         | privateST      | [link](https://doi.org/10.1038/s41598-026-55961-4)     | -                                                   |
| 2026 | **CDCellEx: A Context-Aware and Deconvolution-Guided MIL Framework for Predicting Single-Cell Spatial Gene Expression from H\&E Images**     | MICCAI            | CDCellEx       | [link](https://doi.org/10.1007/978-981-92-3498-1_41)   | -                                                   |
| 2026 | **Cross-Modality Alignment of Spatial Transcriptomics, Multiplexed Imaging, and Histology with PHARAOH**                                     | Research Square   | PHARAOH        | [link](https://doi.org/10.21203/rs.3.rs-9954002/v1)    | [link](https://github.com/yaosicong1999/PHARAOH)    |
| 2026 | **Cycle-consistent deep generative modeling unifies cellular states across unpaired spatial and single-cell modalities**                     | bioRxiv           | multiTME       | [link](https://doi.org/10.64898/2026.05.25.727736)     | [link](https://github.com/tansey-lab/multitme)      |
| 2026 | **SpaFactor: Lightweight Spatial Context-Aware Gene Program Modeling for Histology-to-Transcriptomics Inference**                            | arXiv             | SpaFactor      | [link](https://doi.org/10.48550/arXiv.2609.28563)      | -                                                   |
| 2026 | **ViMST: vision transformer-based dual modality multi-task graph contrastive network for spatial transcriptomics microenvironment analysis** | BMC Biol.         | ViMST          | [link](https://doi.org/10.1186/s12915-026-02676-7)     | [link](https://doi.org/10.5281/zenodo.20638204)     |
| 2026 | **HistoSweep enables cellular-resolution tissue quality control for gigapixel images in digital pathology and spatial omics**                | bioRxiv           | HistoSweep     | [link](https://doi.org/10.64898/2026.01.30.702675)     |[link](https://github.com/amesch441-o1/HistoSweep)                                                 |


#### 🟦 2025


| Year | Title                                                                                                                                                   | Venue              | Method        | Paper                                                                        | Code                                                           |
| ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------ | ------------- | ---------------------------------------------------------------------------- | -------------------------------------------------------------- |
| 2025 | **Learning Relative Gene Expression Trends from Pathology Images in Spatial Transcriptomics** | NeurIPS | STRank | [link]([https://doi.org/10.1093/bioinformatics/btaf363](https://proceedings.neurips.cc/paper_files/paper/2025/hash/7d535a224c8ae54ba75bac0457b6b279-Abstract-Conference.html)) | [link](https://github.com/naivete5656/STRank) |
| 2025 | **DANet: spatial gene expression prediction from H&E histology images through dynamic alignment** | Brief. Bioinform. | DANet | [link](https://doi.org/10.1093/bib/bbaf422) | [link](https://github.com/202324131016T/DANet) |
| 2025 | **Inferring multi-slice spatially resolved gene expression from H&E-stained histology images with STMCL** | Methods | STMCL | [link](https://doi.org/10.1016/j.ymeth.2024.11.016) | [link](https://github.com/wenwenmin/STMCL) |
| 2025 | **SciSt: single-cell reference-informed spatial gene expression prediction from pathological images** | Brief. Bioinform. | SciSt | [link](https://doi.org/10.1093/bib/bbaf613) | [link](https://github.com/liyixin12139/SciSt) |
| 2025 | **HoloTea: 3D-Guided Scalable Flow Matching for Generating Volumetric Tissue Spatial Transcriptomics from Serial Histology** | arXiv | HoloTea | [link](https://arxiv.org/abs/2511.14613) | - |
| 2025 | **DeepSpot: Leveraging Spatial Context for Enhanced Spatial Transcriptomics Prediction from H&E Images**                                                | medRxiv            | DeepSpot      | [link](https://www.medrxiv.org/content/10.1101/2025.02.09.25321567v3)        | [link](https://github.com/ratschlab/DeepSpot)                  |
| 2025 | **DeepSpot2Cell: Predicting Virtual Single-Cell Spatial Transcriptomics from H&E images using Spot-Level Supervision**                                  | NeurIPS Imageomics | DeepSpot2Cell | [link](https://www.biorxiv.org/content/10.1101/2025.09.23.678121v3)          | [link](https://github.com/ratschlab/DeepSpot2Cell)             |
| 2025 | **Multi-modal topology-embedded graph learning for spatially resolved genes prediction from pathology images with prior gene similarity information** | CVPR | M2TGLGO         | [link](https://ieeexplore.ieee.org/abstract/document/11091830) | - |
| 2025 | **MERGE: Multi-faceted Hierarchical Graph-based GNN for Gene Expression Prediction from Whole Slide Histopathology Images**                             | CVPR | MERGE         | [link](https://arxiv.org/abs/2412.02601) | [link](https://github.com/ags3927/MERGE) |
| 2025 | **High-parameter spatial multi-omics through histology-anchored integration**                                                                           | Nat. Methods       | SpatialEx     | [link](https://doi.org/10.1038/s41592-025-02926-6)                           | [link](https://github.com/KEAML-JLU/SpatialEx)                 |
| 2025 | **PRTS: Predicting Single-Cell Spatial Transcriptomic Maps from Histological Images**                                                                   | Research           | PRTS          | [link](https://doi.org/10.34133/research.0961)                               | [link](https://github.com/morkwok/PRTS)                        |
| 2025 | **Generating crossmodal gene expression from cancer histopathology improves multimodal AI predictions**                                                 | Nat. Commun.       | PathGen       | [link](https://doi.org/10.1038/s41467-025-66961-9)                           | [link](https://github.com/Samiran-Dey/PathGen)                 |
| 2025 | **Reg2ST: recognizing potential patterns from gene expression for spatial transcriptomics prediction**                                                  | Brief. Bioinform.  | Reg2ST        | [link](https://doi.org/10.1093/bib/bbaf425)                                  | [link](https://github.com/Holly-Wang/Reg2ST)                   |
| 2025 | **STPath: a generative foundation model for integrating spatial transcriptomics and whole-slide images**                                                | npj Digit. Med.    | STPath        | [link](https://www.nature.com/articles/s41746-025-02020-3)                   | [link](https://github.com/Graph-and-Geometric-Learning/STPath) |
| 2025 | **A deep learning-based multiscale integration of spatial omics with tumor morphology**                                                                 | Nat. Commun.       | MISO          | [link](https://www.nature.com/articles/s41467-025-66691-y)                   | [link](https://github.com/owkin/miso_code)                     |
| 2025 | **Spatial gene expression at single-cell resolution from histology using deep learning with GHIST**                                                     | Nat. Methods       | GHIST         | [link](https://www.nature.com/articles/s41592-025-02795-z)                   | [link](https://github.com/SydneyBioX/GHIST)                    |
| 2025 | **FmH2ST: foundation model-based spatial transcriptomics generation from histological images**                                                          | Nucleic Acids Res. | FmH2ST        | [link](https://doi.org/10.1093/nar/gkaf865)                                  | [link](https://www.sdu-idea.cn/codes.php?name=FmH2ST)          |
| 2025 | **A visual–omics foundation model to bridge histopathology with spatial transcriptomics**                                                               | Nat. Methods       | OmiCLIP       | [link](https://www.nature.com/articles/s41592-025-02707-1)                   | [link](https://github.com/GuangyuWangLab2021/Loki)             |
| 2025 | **Scalable Generation of Spatial Transcriptomics from Histology Images via Whole-Slide Flow Matching**                                                  | ICML               | STFlow        | [link](https://arxiv.org/abs/2506.05361)                                     | [link](https://github.com/Graph-and-Geometric-Learning/STFlow) |
| 2025 | **Gene-DML: Dual-Pathway Multi-Level Discrimination for Gene Expression Prediction from Histopathology Images**                                         | arXiv              | Gene-DML      | [link](https://arxiv.org/abs/2507.14670)                                     | [link](https://github.com/hrlblab/Img2ST-Net)                  |
| 2025 | **Spatial Transcriptomics Expression Prediction from Histopathology Based on Cross-Modal Mask Reconstruction and Contrastive Learning**                 | arXiv              | CMRCNet       | [link](https://arxiv.org/abs/2506.08854)                                     | -                                                              |
| 2025 | **Img2ST-Net: Efficient High-Resolution Spatial Omics Prediction from Whole Slide Histology Images via Fully Convolutional Image-to-Image Learning**    | arXiv              | Img2ST-Net    | [link](https://arxiv.org/abs/2508.14393)                                     | [link](https://github.com/hrlblab/Img2ST-Net)                  |
| 2025 | **MV-Hybrid: Improving Spatial Transcriptomics Prediction with Hybrid State Space-Vision Transformer Backbone in Pathology Vision Foundation Models**   | MICCAI Workshop    | MV-Hybrid     | [link](https://arxiv.org/abs/2508.00383)                                     | [link](https://github.com/deepnoid-ai/MVHybrid)                |
| 2025 | **Diffusion Generative Modeling for Spatially Resolved Gene Expression Inference from Histology Images**                                                | ICLR               | Stem          | [link](https://arxiv.org/abs/2501.15598)                                     | [link](https://github.com/SichenZhu/Stem)                      |
| 2025 | **M2ORT: Many-To-One Regression Transformer for Spatial Transcriptomics Prediction from Histopathology Images**                                         | AAAI               | M2ORT         | [link](https://ojs.aaai.org/index.php/AAAI/article/view/32830/34985)         | [link](https://github.com/Dootmaan/M2OST)                      |
| 2025 | **Systematic inference of super-resolution cell spatial profiles from histology images**                                                       | Nat. Commun.              | HistoCell     | [link](https://doi.org/10.1038/s41467-025-57072-6)      | -                                                        |
| 2025 | **Bridging cell morphological behaviors and molecular dynamics in multi-modal spatial omics with MorphLink**                                   | Nat. Commun.              | MorphLink     | [link](https://doi.org/10.1038/s41467-025-61142-0)      | [link](https://github.com/jianhuupenn/MorphLink)         |
| 2025 | **MuCST: restoring and integrating heterogeneous morphology images and spatial transcriptomics data with contrastive learning**                | Genome Med.               | MuCST         | [link](https://doi.org/10.1186/s13073-025-01449-1)      | [link](https://github.com/xkmaxidian/MuCST)              |
| 2025 | **SIGEL: a context-aware genomic representation learning framework for spatial genomics analysis**                                             | Genome Biol.              | SIGEL         | [link](https://doi.org/10.1186/s13059-025-03748-7)      | [link](https://github.com/WLatSunLab/SIGEL)              |
| 2025 | **DiSTect: a Bayesian model for disease-associated gene discovery and prediction in spatial transcriptomics**                                  | Bioinformatics            | DiSTect       | [link](https://doi.org/10.1093/bioinformatics/btaf530)  | [link](https://github.com/StaGill/DiSTect)               |
| 2025 | **Predicting fine-grained cell types from histology images through cross-modal learning in spatial transcriptomics**                           | Bioinformatics            | CUCA          | [link](https://doi.org/10.1093/bioinformatics/btaf201)  | [link](https://doi.org/10.5281/zenodo.15087256)          |
| 2025 | **Path2Omics Enhances Transcriptomic and Methylation Prediction Accuracy from Tumor Histopathology**                                           | Cancer Res.               | Path2Omics    | [link](https://doi.org/10.1158/0008-5472.CAN-25-4350)   | [link](https://github.com/danhtaihoang/path2omics)       |
| 2025 | **SpaViT: Self-Supervised Prediction of High-Resolution Spatial Transcriptomics with Vision Transformer**                                      | Tsinghua Sci. Technol.    | SpaViT        | [link](https://doi.org/10.26599/TST.2025.9010087)       | [link](https://github.com/wenwenmin/SpaViT)              |
| 2025 | **Cellular-Resolution Reconstruction of Spatial Transcriptomics from Histology Images via Foundation Models and KANs**                         | IEEE BIBM                 | Hist2SR       | [link](https://doi.org/10.1109/BIBM66473.2025.11356072) | -                                                        |
| 2025 | **Inferring spatial gene expression from tissue images using large-scale histology foundation model with SpaFoundation**                       | bioRxiv                   | SpaFoundation | [link](https://doi.org/10.1101/2025.08.07.669202)       | [link](https://github.com/NingZhangCSUBio/SpaFoundation) |
| 2025 | **Multi-task spatial omics analytics for high-precision modeling of tissue architecture with STAX**                                            | bioRxiv                   | STAX          | [link](https://doi.org/10.64898/2025.12.30.697018)      | [link](https://github.com/CocoGzh/STAX)                  |
| 2025 | **Learning single-cell spatial context through integrated spatial multiomics with CORAL**                                                      | bioRxiv                   | CORAL         | [link](https://doi.org/10.1101/2025.02.01.636038)       | [link](https://github.com/zou-group/CORAL)               |
| 2025 | **AGP-Net: A Universal Network for Gene Expression Prediction of Spatial Transcriptomics**                                                     | bioRxiv                   | AGP-Net       | [link](https://doi.org/10.1101/2025.03.09.642276)       | -                                                        |
| 2025 | **Histology-Based Virtual RNA Inference Identifies Pathways Associated With Metastasis Risk in Colorectal Cancer**                             | Mod. Pathol.              | -             | [link](https://doi.org/10.1016/j.modpat.2025.100866)    | -                                                        |
| 2025 | **HaDM-ST: Histology-Assisted Differential Modeling for Spatial Transcriptomics Generation**                                                   | LNCS                      | HaDM-ST       | [link](https://doi.org/10.1007/978-3-032-06624-4_14)    | -                                                        |
| 2025 | **From Spots to Pixels: Dense Spatial Gene Expression Prediction from Histology Images**                                                       | arXiv                     | -             | [link](https://doi.org/10.48550/arXiv.2503.01347)       | -                                                        |




#### 🟩 2024


| Year | Title                                                                                                                                                                          | Venue              | Method         | Paper                                                                                                                                                                       | Code                                               |
| ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------ | -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| 2024 | **HE2Gene: image-to-RNA translation via multi-task learning for spatial transcriptomics data** | Bioinformatics | HE2Gene | [link](https://doi.org/10.1093/bioinformatics/btae343) | [link](https://github.com/Microbiods/HE2Gene) |
| 2024 | **Harnessing TME depicted by histological images to improve cancer prognosis through a deep learning system** | Cell Rep. Med. | IGI-DL | [link](https://doi.org/10.1016/j.xcrm.2024.101536) | [link](https://github.com/ruitian-olivia/IGI-DL) |
| 2024 | **Spatial transcriptomics analysis of gene expression prediction using exemplar guided graph neural network** | Pattern Recognition | EGGN | [link](https://doi.org/10.1016/j.patcog.2023.109966) | [link](https://github.com/Yan98/EGN) |
| 2024 | **Gene expression prediction from histology images via hypergraph neural networks** | Brief. Bioinform. | HGGEP | [link](https://doi.org/10.1093/bib/bbae500) | [link](https://github.com/QSong-github/HGGEP) |
| 2024 | **STFormer: learning to explore spot relationships for spatial transcriptomics prediction from histology of colorectal cancer** | IEEE EMBC | STFormer | [link](https://doi.org/10.1109/EMBC53108.2024.10782295) | - |
| 2024 | **Inferring single-cell spatial gene expression with tissue morphology via explainable deep learning** | bioRxiv | SPiRiT | [link](https://doi.org/10.1101/2024.06.12.598686) | - |
| 2024 | **: a deep learning method for predicting spatial transcriptomics from histological images** | Brief. Bioinform. | THItoGene     | [link](https://doi.org/10.1093/bib/bbad464) | [link](https://github.com/yrjia1015/THItoGene) |
| 2024 | **Transcriptomics-guided slide representation learning in computational pathology** | CVPR | TANGLE     | [link](https://ieeexplore.ieee.org/abstract/document/10656058) | [link](https://github.com/mahmoodlab/TANGLE) |
| 2024 | **HistoSPACE: Histology-inspired spatial transcriptome prediction and characterization engine** | Methods | HistoSPACE     | [link](https://doi.org/10.1016/j.ymeth.2024.11.002) | [link](https://github.com/BianChang/HEMIT-DATASET) |
| 2024 | **Multimodal contrastive learning for spatial gene expression prediction using histology images**                                                                              | Brief. Bioinform.  | mclSTExp       | [link](https://doi.org/10.1093/bib/bbae551)                                                                                                                                 | [link](https://github.com/shizhiceng/mclSTExp)     |
| 2024 | **HEMIT: H&E to Multiplex-immunohistochemistry Image Translation with Dual-Branch Pix2pix Generator**                                                                          | arXiv              | HEMIT          | [link](https://arxiv.org/abs/2403.18501)                                                                                                                                    | [link](https://github.com/BianChang/HEMIT-DATASET) |
| 2024 | **Edge-relational window-attentional graph neural network for gene expression prediction in spatial transcriptomics analysis**                                                 | Comput. Biol. Med. | ErwaNet        | [link](https://doi.org/10.1016/j.compbiomed.2024.108449)                                                                                                                    | [link](https://github.com/biyecc/ErwaNet)          |
| 2024 | **A deep-learning framework to predict cancer treatment response from histopathology images through imputed transcriptomics**                                                  | Nat. Cancer        | ENLIGHT-DeepPT | [link](https://doi.org/10.1038/s43018-024-00793-2)                                                                                                                          | [link](https://doi.org/10.5281/zenodo.11125591)    |
| 2024 | **Transformer with convolution and graph-node co-embedding: An accurate and interpretable vision backbone for predicting gene expressions from local histopathological image** | Med. Image Anal.   | TCGN           | [link](https://doi.org/10.1016/j.media.2023.103040)                                                                                                                         | [link](https://github.com/lugia-xiao/TCGN)         |
| 2024 | **Accurate spatial gene expression prediction by integrating multi-resolution features**                                                                                       | CVPR               | TRIPLEX        | [link](https://openaccess.thecvf.com/content/CVPR2024/html/Chung_Accurate_Spatial_Gene_Expression_Prediction_by_Integrating_Multi-Resolution_Features_CVPR_2024_paper.html) | [link](https://github.com/NEXGEM/TRIPLEX)          |
| 2024 | **High-Resolution Spatial Transcriptomics from Histology Images using HisToSGE**                                                                                       | IEEE BIBM                      | HisToSGE  | [link](https://doi.org/10.1109/BIBM62325.2024.10822048) | [link](https://github.com/wenwenmin/HisToSGE)      |
| 2024 | **Integrating spatial transcriptomics and bulk RNA-seq: predicting gene expression with enhanced resolution through graph attention networks**                         | Brief. Bioinform.              | STGAT     | [link](https://doi.org/10.1093/bib/bbae316)             | [link](https://github.com/compbiolabucf/STGAT)     |
| 2024 | **A contrastive learning approach to integrate spatial transcriptomics and histological images**                                                                       | Comput. Struct. Biotechnol. J. | ConGcR    | [link](https://doi.org/10.1016/j.csbj.2024.04.039)      | -                                                  |
| 2024 | **A Fused Transformer-based Model for Gene Expression Prediction using Histopathology Images**                                                                         | IEEE BIBM                      | -         | [link](https://doi.org/10.1109/BIBM62325.2024.10821923) | -                                                  |



#### 🟨 2023 and Earlier


| Year | Title                                                                                                                                           | Venue             | Method    | Paper                                                                                                                                                      | Code                                          |
| ---- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ----------------- | --------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------- |
| 2023 | **Spatially resolved gene expression prediction from histology images via bi-modal contrastive learning**                                       | NeurIPS           | BLEEP     | [link](https://arxiv.org/pdf/2306.01859)                                                                                                                   | [link](https://github.com/bowang-lab/BLEEP)   |
| 2023 | **SEPAL: spatial gene expression prediction from local graphs**                                                                                 | ICCV              | SEPAL     | [link](https://openaccess.thecvf.com/content/ICCV2023W/CVAMD/papers/Mejia_SEPAL_Spatial_Gene_Expression_Prediction_from_Local_Graphs_ICCVW_2023_paper.pdf) | [link](https://github.com/BCV-Uniandes/SEPAL) |
| 2023 | **Breast cancer histopathology image-based gene expression prediction using spatial transcriptomics data and deep learning**                    | Sci. Rep.         | BrST-Net  | [link](https://doi.org/10.1038%2Fs41598-023-40219-0)                                                                                                       | [link](https://github.com/Mamunur-20/BrSTNet) |
| 2023 | **Exemplar guided deep neural network for spatial transcriptomics analysis of gene expression prediction**                                      | CVPR              | EGN       | [link](https://arxiv.org/abs/2210.16721)                                                                                                                   | [link](https://github.com/Yan98/EGN)          |
| 2022 | **Spatial transcriptomics prediction from histology jointly through transformer and graph neural networks**                                     | Brief. Bioinform. | Hist2ST   | [link](https://doi.org/10.1093/bib/bbac297)                                                                                                                | [link](https://github.com/biomed-AI/Hist2ST)  |
| 2022 | **Efficient prediction of a spatial transcriptomics profile better characterizes breast cancer tissue sections without costly experimentation** | Sci. Rep.         | DeepSpaCE | [link](https://www.nature.com/articles/s41598-022-07685-4)                                                                                                 | [link](https://github.com/tmonjo/DeepSpaCE)   |
| 2021 | **All you need is color: image based spatial gene expression prediction using neural stain learning** | Springer CCIS | NSL | [link](https://doi.org/10.1007/978-3-030-93733-1_32) | - |
| 2021 | **Leveraging information in spatial transcriptomics to predict super-resolution gene expression from histology images in tumors**               | bioRxiv           | HisToGene | [link](https://www.biorxiv.org/content/10.1101/2021.11.28.470212v1)                                                                                        | [link](https://github.com/maxpmx/HisToGene)   |
| 2020 | **Integrating spatial gene expression and breast tumour morphology via deep learning**                                                          | Nat. Biomed. Eng. | ST-Net    | [link](https://www.nature.com/articles/s41551-020-0578-x)                                                                                                  | [link](https://github.com/bryanhe/ST-Net)     |


---

### H&E Enhanced Spatial Transcriptomics

> Methods that use H&E histology images to **enhance** existing spatial transcriptomics measurements — deconvolution, super-resolution, densification, imputation, interpolation, 3D / continuous-field reconstruction, and restoration — rather than generating molecular profiles from H&E alone.

#### 🟪 2026

| Year | Title | Venue | Method     | Paper | Code |
| ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------ | ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| 2026 | **Spaceland: Histology-Guided Reconstruction of High-Resolution Whole-Organ 3D Molecular Atlases from Sparse Spatial Transcriptomics** | bioRxiv | Spaceland | [link](https://www.biorxiv.org/content/10.64898/2026.07.23.739686v1.full) |  - |
| 2026 | **SpaReg: sparsity-based 3D reconstruction of tissue microenvironments at native resolution across morphological and spatial molecular modalities** | bioRxiv | SpaReg | [link](https://doi.org/10.64898/2026.09.28.754175) |  [link](https://github.com/uttamLab/SpaReg) |
| 2026 | **FineST: contrastive learning integrates histology and spatial transcriptomics for nuclei-resolved ligand-receptor analysis**               | Nat. Commun.      | FineST         | [link](https://doi.org/10.1038/s41467-026-70528-7)     | [link](https://github.com/StatBiomed/FineST)        |
| 2026 | **Unlocking single-cell level and continuous whole-slide insights in spatial transcriptomics with PanoSpace**                                | Nat. Comput. Sci. | PanoSpace      | [link](https://doi.org/10.1038/s43588-025-00938-y)     | [link](https://github.com/hehuifeng/PanoSpace)      |
| 2026 | **The interpretable multimodal dimension reduction framework SpaHDmap enhances resolution in spatial transcriptomics**                       | Nat. Cell Biol.   | SpaHDmap       | [link](https://doi.org/10.1038/s41556-025-01838-z)     | [link](https://github.com/sldyns/SpaHDmap)          |
| 2026 | **SpatioCell: deep integration of histology and spatial transcriptomics for profiling the cellular microenvironment at single-cell level**   | Sci. Bull.        | SpatioCell     | [link](https://doi.org/10.1016/j.scib.2026.06.006)     | [link](https://github.com/JacquelineH22/SpatioCell) |
| 2026 | **Image-guided spatial omics enhancement reveals hidden spatial microstructures**                                                            | Bioinformatics    | Bell / mmBell  | [link](https://doi.org/10.1093/bioinformatics/btag596) | -                                                   |
| 2026 | **DeSpaST: deconvoluting spatial transcriptomics signals to cell-level resolution using histology images**                                   | Brief. Bioinform. | DeSpaST        | [link](https://doi.org/10.1093/bib/bbag415)            | [link](https://github.com/QinZhou-work/DeSpaST)     |
| 2026 | **STORM: spatial transcriptomics optimization by resolution via matrix factorization**                                                       | Brief. Bioinform. | STORM          | [link](https://doi.org/10.1093/bib/bbag324)            | [link](https://github.com/denizgurarslan/STORM)     |
| 2026 | **HEDeST: An Integrative Approach to Enhance Spatial Transcriptomic Deconvolution with Histology**                                           | bioRxiv           | HEDeST         | [link](https://doi.org/10.64898/2026.01.06.697922)     | [link](https://github.com/sysbio-curie/HEDeST)      |
| 2026 | **HiFi-ST: High-Fidelity Reconstruction of Continuous Spatial Transcriptomic Expression Fields via Conditional Neural Fields**               | bioRxiv           | HiFi-ST        | [link](https://doi.org/10.64898/2026.06.29.735170)     | -                                                   |
| 2026 | **Trustworthy super-resolution reconstruction across spatial omics modalities**                                                              | bioRxiv           | spEnhance      | [link](https://doi.org/10.64898/2026.09.25.754471)     | [link](https://github.com/dsong-lab/spEnhance)      |
| 2026 | **Towards Universal Spatial Transcriptomics Super-Resolution: A Generalist Physically Consistent Flow Matching Framework**                   | KDD               | SRast          | [link](https://doi.org/10.1145/3770855.3818973)        | [link](https://github.com/bridge1924/SRast)         |
| 2026 | **UniST: A Unified Computational Framework for 3D Spatial Transcriptomics Reconstruction**                                                   | bioRxiv           | UniST          | [link](https://doi.org/10.64898/2026.03.12.711362)     | -                                                   |
| 2026 | **STAID: A Self-Refining Deep Learning Framework for Spatial Cell-Type Deconvolution with Biologically Informed Modeling**                   | Adv. Sci.         | STAID          | [link](https://doi.org/10.1002/advs.75607)             |  [link](https://github.com/jxLiu-bio/STAID)                                                |
| 2026 | **MINT infers the latent single-cell spatial transcriptome from paired histology**                                                           | bioRxiv           | MINT           | [link](https://doi.org/10.64898/2026.09.16.751717)     | -                                                   |
| 2026 | **SpatialCell AI achieves reference-free single-cell resolution from spot-based spatial transcriptomics through morphology**                 | Sci. Rep.         | SpatialCell AI | [link](https://doi.org/10.1038/s41598-026-55246-w)     | [link](https://github.com/Spatialcell/spatialcell-ai-validation/tree/main) |
| 2026 | **STITCH: Spatial Transcriptomics Imputation via Flow Matching with Internal Learning**                                                      | bioRxiv           | STITCH         | [link](https://doi.org/10.64898/2026.06.03.729557)     | [link](https://github.com/WANG-SUI/STITCH)                                                |
| 2026 | **Sparser2Sparse: Single-shot Sparser-to-Sparse Learning for Spatial Transcriptomics Imputation with Natural Image Co-learning**             | IEEE JBHI         | S2S-ST         | [link](https://doi.org/10.1109/JBHI.2026.3679252)      | [link](https://github.com/Yaoyu-F/S2S-ST)           |
| 2026 | **Decoding spatial transcriptomics across multicellular and subcellular resolutions**                                                        | Nat. Commun.      | STARS          | [link](https://doi.org/10.1038/s41467-026-72872-0)     |  [link](https://github.com/Zhaocy-Research/STARS/tree/main)|


#### 🟦 2025 and Earlier

| Year | Title | Venue | Method     | Paper | Code |
| ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------ | ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| 2025 | **Thor: a platform for cell-level investigation of spatial transcriptomics and histology** | Nat. Commun.    | Thor | [link](https://www.nature.com/articles/s41467-025-62593-1) | [link](https://github.com/GuangyuWangLab2021/Thor) |
| 2025 | **HECLIP: histology-enhanced contrastive learning for imputation of transcriptomics profiles** | Bioinformatics | HECLIP | [link](https://doi.org/10.1093/bioinformatics/btaf363) | [link](https://github.com/QSong-github/HECLIP) |
| 2025 | **Scaling up spatial transcriptomics for large-sized tissues: uncovering cellular-level tissue architecture beyond conventional platforms with iSCALE** | Nat. Methods       | iSCALE        | [link](https://www.nature.com/articles/s41592-025-02770-8)                   | [link](https://github.com/amesch441/iSCALE)                    |
| 2025 | **STHD: probabilistic cell typing of single spots in whole transcriptome spatial data with high definition**                                   | Genome Biol.              | STHD          | [link](https://doi.org/10.1186/s13059-025-03608-4)      | [link](https://github.com/yi-zhang/STHD)                 |
| 2025 | **STForte: tissue context-specific encoding and consistency-aware spatial imputation for spatially resolved transcriptomics**                  | Brief. Bioinform.         | STForte       | [link](https://doi.org/10.1093/bib/bbaf174)             | [link](https://github.com/poncey/STForte)                |
| 2025 | **TSRST: A LongNet Transformer Model for Imputing Super-Resolution Spatial Transcriptomics**                                                   | IEEE BIBM                 | TSRST         | [link](https://doi.org/10.1109/BIBM66473.2025.11357199) | [link](https://github.com/wppqprwe/TSRST)                |
| 2025 | **A Foundational Generative Model for Cross-platform Unified Enhancement of Spatial Transcriptomics**                                          | bioRxiv                   | FOCUS         | [link](https://doi.org/10.64898/2025.12.23.696267)      | [link](https://github.com/LHY1007/FOCUS/)                                                      |
| 2025 | **Deep learning-based 3D spatial transcriptomics with X-Pression**                                                                             | bioRxiv                   | X-Pression    | [link](https://doi.org/10.1101/2025.03.21.644627)       | [link](https://github.com/rockdeme/x-pression)                                                    |
| 2025 | **Single-cell spatial multi-omics molecular pathology enabled by SuperFocus**                                                                  | bioRxiv                   | SuperFocus    | [link](https://doi.org/10.64898/2025.12.26.696575)      | [link](https://github.com/yaolu53/SuperFocus)                                                      |
| 2025 | **SpaVGN: A hybrid deep learning framework for high-resolution spatial transcriptomics data reconstruction and spatial domain identification** | PLoS ONE                  | SpaVGN        | [link](https://doi.org/10.1371/journal.pone.0329122)    |[link](https://github.com/BIOQM/SpaVGN/tree/master)                                              |
| 2025 | **Adaptive Spatial Transcriptomics Interpolation via Cross-modal Cross-slice Modeling**                                                        | MICCAI                      | -             | [link](https://doi.org/10.1007/978-3-032-04927-8_5)     | [link](https://github.com/XiaofeiWang2018/C2-STi)                                                       |
| 2025 | **Geometry-informed multimodal fusion network for enhancing high-density spatial transcriptomics from histology images** | Eng. Appl. Artif. Intell. | HisHRST       | | [link](https://www.sciencedirect.com/science/article/abs/pii/S0952197625026788) |[link](https://github.com/wenwenmin/HisHRST)                                         |
| 2024 | **Innovative super-resolution in spatial transcriptomics: a transformer model exploiting histology images and spatial gene expression** | Brief. Bioinform. | TransformerST | [link](https://doi.org/10.1093/bib/bbae052) | [link](https://github.com/Zhaocy-Research/TransformerST) |
| 2024 | **Inferring super-resolution tissue architecture by integrating spatial transcriptomics with histology**                                                                       | Nat. Biotechnol.   | iStar          | [link](https://doi.org/10.1038/s41587-023-02019-9)                                                                                                                          | [link](https://github.com/daviddaiweizhang/istar)  |
| 2024 | **High-density generation of spatial transcriptomics with STAGE**                                                                                                      | Nucleic Acids Res.             | STAGE     | [link](https://doi.org/10.1093/nar/gkae294)             | -                                                  |
| 2024 | **Tissue characterization at an enhanced resolution across spatial omics platforms with deep generative model**                                                        | Nat. Commun.                   | soScope   | [link](https://doi.org/10.1038/s41467-024-50837-5)      | -                                                  |
| 2024 | **STASCAN deciphers fine-resolution cell distribution maps in spatial transcriptomics by deep learning**                                                               | Genome Biol.                   | STASCAN   | [link](https://doi.org/10.1186/s13059-024-03421-5)      | [link](https://github.com/AbbyWY/STASCAN)          |
| 2024 | **ImSpiRE: image feature-aided spatial resolution enhancement method**                                                                                                 | Sci. China Life Sci.           | ImSpiRE   | [link](https://doi.org/10.1007/s11427-023-2636-9)       | [link](https://github.com/Yizhi-Zhang/ImSpiRE)     |
| 2024 | **Inferring single-cell resolution spatial gene expression via fusing spot-based spatial transcriptomics, location, and histology using graph convolutional networks** | Brief. Bioinform.              | scstGCN   | [link](https://doi.org/10.1093/bib/bbae630)             | [link](https://github.com/wenwenmin/scstGCN)       |
| 2024 | **Cross-Modal Diffusion Modelling for Super-Resolved Spatial Transcriptomics**                                                                                         | MICCAI                         | C3-Diff   | [link](https://doi.org/10.1007/978-3-031-72384-1_10)    | [link](https://github.com/XiaofeiWang2018/C3-Diff) |
| 2024 | **Generation of super-resolution images from barcode-based spatial transcriptomics by deep image prior**                                                               | Cell Rep. Methods              | SuperST   | [link](https://doi.org/10.1016/j.crmeth.2024.100937)    | -                                                  |
| 2024 | **Recovering single-cell expression profiles from spatial transcriptomics with scResolve**                                                                             | Cell Rep. Methods              | scResolve | [link](https://doi.org/10.1016/j.crmeth.2024.100864)    | [link](https://github.com/chenhcs/scResolve)       |
| 2022 | **Super-resolved spatial transcriptomics by deep data fusion** | Nat. Biotechnol. | XFuse | [link](https://doi.org/10.1038/s41587-021-01075-3) | [link](https://github.com/ludvb/xfuse) |

---

### H&E To Spatial Proteomics


| Year | Title | Venue | Method | Paper | Code |
|------|-------|-------|--------|-------|------|
| 2026 | The deep learning framework Hist2Prot infers single-cell spatial proteomics from histology to predict biomarkers and clinical outcomes | Nat. Cancer | Hist2Prot | [Paper](https://www.nature.com/articles/s43018-026-01270-8) | [Code](https://github.com/Jsf826/Hist2Prot) |
| 2026 | HOPE: Interpretable Histology Analysis with Spatial Omics-Derived Signatures for Precision Oncology | bioRxiv | HOPE | [Paper](https://www.biorxiv.org/content/10.64898/2026.06.03.729847v1.full.pdf) | [Code](https://github.com/wangtyi/HOPE) |
| 2026 | OmicsFM brings proteomics into the foundation model era | bioRxiv | OmicsFM | [Paper](https://www.biorxiv.org/content/10.64898/2026.08.25.747021v1) | [Code](https://github.com/CompOmics/OmicsFM) |
| 2026 | The Virtual Tissues foundation model resolves spatial proteomics across scales | Nature | VirTues | [Paper](https://www.nature.com/articles/s41586-026-10884-y) | [Code](https://github.com/bunnelab/virtues) |
| 2026 | Cellular architecture and neighborhood-informed virtual spatial tumor profiling from histopathology | Cell | CANVAS | [Paper](https://www.cell.com/cell/fulltext/S0092-8674(26)00590-8) | [Code](https://github.com/lilab-stanford/CANVAS) |
| 2026 | AI-enabled virtual spatial proteomics from histopathology for interpretable biomarker discovery in lung cancer | Nat. Med. | HEX | [Paper](https://www.nature.com/articles/s41591-025-04060-4) | [Code](https://github.com/lilab-stanford/HEX) |
| 2026 | GigaPath-Flash and GigaTIME-Flash: Efficient Pathology Foundation Models for Whole-Slide and Tumor Microenvironment Analysis | arXiv | GigaTIME-Flash | [Paper](https://arxiv.org/abs/2607.18218) | [Code](https://github.com/prov-gigatime/GigaTIME) |
| 2026 | Virtual Multiplex Staining for Histological Images using a Marker-wise Conditioned Diffusion Model | AAAI | DiffVS | [Paper](https://arxiv.org/abs/2508.14681) | [Code](https://github.com/hvcl/DiffVS) |
| 2026 | Diffusion-based virtual multi-stain staining for pituitary adenoma histopathology | Comput. Med. Imaging Graph. | One-to-many diffusion | [Paper](https://doi.org/10.1016/j.compmedimag.2026.102723) | - |
| 2025 | Multimodal AI generates virtual population for tumor microenvironment modeling | Cell | GigaTIME | [Paper](https://doi.org/10.1016/j.cell.2025.11.016) | [Code](https://github.com/prov-gigatime/GigaTIME) |
| 2025 | ROSIE: AI generation of multiplex immunofluorescence staining from histopathology images | Nat. Commun. | ROSIE | [Paper](https://www.nature.com/articles/s41467-025-62346-0) | [Code](https://huggingface.co/ericwu09/ROSIE) |
| 2025 | Histopathology-based protein multiplex generation using deep learning | Nat. Mach. Intell. | HistoPlexer | [Paper](https://www.nature.com/articles/s42256-025-01074-y) | [Code](https://github.com/ratschlab/HistoPlexer) |
| 2025 | Multiplex Immunofluorescence Prediction from H&E Images using ViT Foundation Models | Comput. Biol. Med. | MIPHEI-vit | [Paper](https://doi.org/10.1016/j.compbiomed.2026.111564) | - |
| 2024 | Accelerating histopathology workflows with generative AI-based virtually multiplexed tumour profiling | Nat. Mach. Intell. | VirtualMultiplexer | [Paper](https://doi.org/10.1038/s42256-024-00889-5) | [Code](https://github.com/AI4SCR/VirtualMultiplexer) |
| 2024 | HEMIT: H&E to Multiplex-immunohistochemistry Image Translation with Dual-Branch Pix2pix Generator | MICCAI Workshop | HEMIT | [Paper](https://doi.org/10.1007/978-3-031-84525-3_16) | [Code](https://github.com/BianChang/HEMIT-DATASET) |
| 2024 | Pathological Semantics-Preserving Learning for H&E-to-IHC Virtual Staining | MICCAI | PSPStain | [Paper](https://doi.org/10.1007/978-3-031-72083-3_36) | [Code](https://github.com/ccitachi/PSPStain) |
| 2023 | Adaptive Supervised PatchNCE Loss for Learning H&E-to-IHC Stain Translation with Inconsistent Groundtruth Image Pairs | MICCAI | ASP | [Paper](https://doi.org/10.1007/978-3-031-43987-2_61) | [Code](https://github.com/lifangda01/AdaptiveSupervisedPatchNCE) |


---

### H&E To DNA-based alterations


| Year | Title                                                                                                                                          | Venue                 | Method        | Paper                                                                                       | Code                                                                     |
| ---- | ---------------------------------------------------------------------------------------------------------------------------------------------- | --------------------- | ------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| 2026 | **Deep learning predicts gene rearrangements from histopathology in large B-cell lymphoma** | npj Digit. Med. | - | [link](https://doi.org/10.1038/s41746-026-03238-5) | - |
| 2026 | **Deep learning on histopathological images to predict breast cancer recurrence risk and chemotherapy benefit: a multicentre, model development and validation study** | Lancet Oncol. | - | [link](https://doi.org/10.1016/S1470-2045(25)00727-2) | - |
| 2026 | **Spatial biomarker discovery via interpretable semantic learning in histopathology**                | Cancer Cell| PathPrism          | [link](https://www.cell.com/cancer-cell/fulltext/S1535-6108(26)00259-X) | [link](https://github.com/KatherLab/PathPrism)                            |
| 2026 | **Multimodal alignment improves generalizability of genomic biomarker prediction in computational pathology**                | Cell Rep. Methods | MARBLE          | [link](https://doi.org/10.1016/j.crmeth.2026.101578) | [link](https://github.com/microsoft/MARBLE)                            |
| 2026 | **Molecular alterations prediction in gliomas via an interpretable deep learning model: a multicentre and retrospective study**                | Lancet Digit. Health | GMAP          | [link](https://www.thelancet.com/journals/landig/article/PIIS2589-7500(25)00159-1/fulltext) | [link](https://github.com/Bingchao-Zhao/GMAP)                            |
| 2026 | **Confounding factors and biases abound when predicting molecular biomarkers from histological images**                                        | Nat. Biomed. Eng.     | -             | [link](https://www.nature.com/articles/s41551-026-01616-8)                                  | [link](https://github.com/imuhdawood/HistBiases)                         |
| 2025 | **Assessing genotype−phenotype correlations in colorectal cancer with deep learning: a multicentre cohort study**                              | Lancet Digit. Health | -             | [link](https://www.thelancet.com/journals/landig/article/PIIS2589-7500(25)00073-1/fulltext) | [link](https://github.com/KatherLab.)                                    |
| 2025 | **Evidential deep learning-based ALK-expression screening using H&E-stained histopathological images**                                         | npj Digit. Med.       | DeepPATHO     | [link](https://www.nature.com/articles/s41746-025-01981-9)                                  | [link](https://github.com/datax-lab/DeepPATHO)                           |
| 2025 | **Deep learning for predicting prognostic consensus molecular subtypes in cervical cancer from histology images**                              | npj Precis. Oncol.    | -             | [link](https://www.nature.com/articles/s41698-024-00778-5)                                  | [link](https://github.com/ruoyussh/cervical-cms)                         |
| 2025 | **Deep learning using histological images for gene mutation prediction in lung cancer: a multicentre retrospective study**                     | Lancet Oncol.         | DeepGEM       | [link](https://www.sciencedirect.com/science/article/abs/pii/S1470204524005990)             | [link](https://github.com/TencentAILabHealthcare/DeepGEM.git)            |
| 2024 | **Screen Them All: High-Throughput Pan-Cancer Genetic and Phenotypic Biomarker Screening from H&E Whole Slide Images**                         | arXiv                 | -             | [link](https://arxiv.org/html/2408.09554v2)                                                 | [link](https://github.com/Paige-AI/paige-ml-sdk)                         |
| 2024 | **Predicting Genetic Mutation from Whole Slide Images via Biomedical-Linguistic Knowledge Enhanced Multi-label Classification**                | arXiv                 | BPGT          | [link](https://arxiv.org/abs/2406.02990)                                                    | [link](https://github.com/gexinh/BPGT.git)                               |
| 2024 | **Prediction of HER2 Status Based on Deep Learning in H&E-Stained Histopathology Images of Bladder Cancer**                                    | Biomedicines          | CLAM          | [link](https://www.mdpi.com/2227-9059/12/7/1583)                                            | [link](https://github.com/mahmoodlab/CLAM)                               |
| 2024 | **A whole-slide foundation model for digital pathology from real-world data**                                                                  | Nature                | Prov-GigaPath | [link](https://www.nature.com/articles/s41586-024-07441-w)                                  | [link](https://github.com/prov-gigapath/prov-gigapath)                   |
| 2024 | **Digital profiling of gene expression from histology images with linearized attention**                                                       | Nat. Commun.           | SEQUOIA       | [link](https://www.nature.com/articles/s41467-024-54182-5)                                  | [link](https://github.com/gevaertlab/sequoia-pub)                        |
| 2024 | **AI allows pre-screening of FGFR3 mutational status using routine histology slides of muscle-invasive bladder cancer**                        | Nat. Commun.           | -             | [link](https://www.nature.com/articles/s41467-024-55331-6)                                  | [link](https://github.com/PABannier/fgfr3mut)                            |
| 2024 | **Histopathologic image–based deep learning classifier for predicting platinum-based treatment responses in high-grade serous ovarian cancer** | Nat. Commun.           | PathoRiCH     | [link](https://www.nature.com/articles/s41467-024-48667-6)                                  | [link](https://github.com/dmmoon/PathoRICH)                              |
| 2024 | **Clinical utility of receptor status prediction in breast cancer and misdiagnosis identification using deep learning on H&E-stained slides**  | Commun. Med.          | -             | [link](https://www.nature.com/articles/s43856-024-00695-5)                                  | [link](https://github.com/shachar5020/TransformerMIL4ReceptorPrediction) |
| 2023 | **Semi-Supervised, Attention-Based Deep Learning for Predicting TMPRSS2:ERG Fusion Status in Prostate Cancer Using Whole Slide Images**        | Mol. Cancer Res.      | -             | [link](https://pmc.ncbi.nlm.nih.gov/articles/PMC10985477/)                                  | [link](https://github.com/MohamedOmar2020/pca_ERG)                       |
| 2023 | **Optimization of deep learning models for the prediction of gene mutations using unsupervised clustering**                                    | J. Pathol. Clin. Res. | -             | [link](https://pubmed.ncbi.nlm.nih.gov/36376239/)                                           | -                                                                        |

---

### H&E To Others


| Year | Title                                                                                                                            | Venue                         | Method          | Prediction Target            | Paper                                                                | Code                                                               |
| ---- | -------------------------------------------------------------------------------------------------------------------------------- | ----------------------------- | --------------- | ---------------------------- | -------------------------------------------------------------------- | ------------------------------------------------------------------ |
| 2026 | **Hetairos is a histology-based artificial intelligence model for predicting central nervous system tumor methylation subtypes** | Nat. Cancer                 | Hetairos        | **DNA methylation subtypes** | [link](https://www.nature.com/articles/s43018-026-01186-3)           | [link](https://github.com/gerstung-lab/Paion)                      |
| 2026 | **HisToSpatialCNV: an interpretable deep learning method predicting spatial copy number variations from histopathology images**  | Nat. Biomed. Eng. | HisToSpatialCNV | **Spatial CNVs**             | [link](https://www.nature.com/articles/s41551-026-01754-z)           | -                                                                  |
| 2026 | **DeepPathway: Predicting Pathway Expression from Histopathology Images**                                                        | Bioinformatics                | DeepPathway     | **Pathway expression**       | [link](https://doi.org/10.1093/bioinformatics/btag643)               | [link](https://github.com/aahsan045/DeepPathway)                   |
| 2026 | **Ultrarapid deep 3D histology enables intraoperative mapping of glioma infiltration**                                           | Cell                          | ULTRA           | **Glioma infiltration**      | [link](https://www.cell.com/cell/fulltext/S0092-8674%2826%2900824-X) | [link](https://github.com/Zhijie-Liu/Ultrarapid-Deep-3D-Histology) |

---

### RNA To WSI


| Year | Title | Venue | Method  | Paper | Code |
| ---- | --------------------------------------------------------------------------------------------------------------------- | ----------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------- |
| 2026 | **GeneVAR: Causal MeanFlow for Autoregressive Gene-to-WSI Tile Synthesis**                                            | CVPR              | GeneVAR | [link](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhao_GeneVAR_Causal_MeanFlow_for_Autoregressive_Gene-to-WSI_Tile_Synthesis_CVPR_2026_paper.pdf) | [link](https://github.com/JWZhao-uestc/GeneVAR) |
| 2024 | **Generation of synthetic whole-slide image tiles of tumours from RNA-sequencing data via cascaded diffusion models** | Nat. Biomed. Eng. | RNA-CDM | [link](https://www.nature.com/articles/s41551-024-01193-8)                                                                                                   | [link](https://rna-cdm.stanford.edu/)           |

---

### Spatial Multi-Omics Translation

| Year | Title | Venue | Method | Direction | Paper | Code |
| ---- | --------------------------------------------------------------------------------------------------------------------- | ----------------- | ------- | ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------- |
| 2026 | **Multiscale multimodal integration of spatial omics through a deep generative model** | Nature Biotechnology | CORAL |  Spatial Multi-Omics | [link](https://www.nature.com/articles/s41588-026-02821-6) | [code](https://github.com/zou-group/CORAL) |
| 2025 | **Atlas-scale metabolic activities inferred from single-cell and spatial transcriptomics** | bioRxiv | scCellFie | Single-cell/ST → metabolic activity | [link](https://www.biorxiv.org/content/10.1101/2025.05.09.653038v1) | [code](https://github.com/earmingol/sccellfie) |
| 2026 | **xMINT: A Multimodal Integration Transformer for Xenium Gene Imputation** | preprint     | xMINT       | Spatial RNA → Enhanced RNA | - | - |
| 2026 | **SPINE: context-guided iterative protein inference from spatial transcriptomes** | Expert Syst. Appl. | SPINE | Spatial RNA → Protein | [link](https://doi.org/10.1016/j.eswa.2026.133652) | - |
| 2026 | **DPAS-Graph: adaptive spatial-feature relation learning for spatial RNA-to-protein prediction and virtual protein profiling** | Brief. Bioinform. | DPAS-Graph | Spatial RNA → Protein | [link](https://doi.org/10.1093/bib/bbag480) | [link](https://github.com/xmy413/DPAS-Graph) |
| 2026 | **DGAT: a dual-graph attention network for inferring spatial protein landscapes from transcriptomics** | Nat. Commun. | DGAT | Spatial RNA → Protein | [link](https://doi.org/10.1038/s41467-026-73114-z) | [link](https://github.com/osmanbeyoglulab/DGAT) |
| 2026 | **Inference of spatial chromatin accessibility via integration of spatial transcriptomics and single-cell multi-omics data** | Nat. Commun. | ISON | Spatial RNA → ATAC | [link](https://doi.org/10.1038/s41467-026-73948-7) | [link](https://github.com/Durenlab/ISON) |
| 2026 | **Microenvironment-aware transcriptome reconstruction in spatial transcriptomics** | Nat. Commun. | Emerge | Spatial RNA → Enhanced RNA | [link](https://doi.org/10.1038/s41467-026-77349-8) | [link](https://github.com/st-yang97/Emerge) |
| 2026 | **Enhancing pan-cancer spatial transcriptomics at single-cell resolution with stPainter** | Nat. Commun. | stPainter | Spatial RNA → Enhanced RNA | [link](https://www.nature.com/articles/s41467-026-76552-x) | [link](https://github.com/yyh030806/stPainter) |
| 2026 | **NicheTrans: spatial-aware cross-omics translation** | Nat. Methods | NicheTrans | Spatial RNA → Protein / Metabolite | [link](https://doi.org/10.1038/s41592-026-03153-3) | [link](https://github.com/YSTLab/NicheTrans) |
| 2026 | **Reconstructing multi-scale tissue spatial architecture from single-cell RNA-seq with REMAP** | bioRxiv           | REMAP |  RNA → Spatial RNA | [link](https://doi.org/10.64898/2026.02.21.707167)     | [link](https://github.com/ShunzhouJiang/REMAP) |
| 2025 | **Integrating cross-sample and cross-modal data for spatial transcriptomics and metabolomics with SpatialMETA** | Nat. Commun. | SpatialMETA | Spatial RNA ↔ Metabolite   | [link](https://doi.org/10.1038/s41467-025-63915-z) | [link](https://github.com/WanluLiuLab/SpatialMETA) |
| 2025 | **SpaTranslator: A deep generative framework for universal spatial multi-omics cross-modality translation** | bioRxiv | SpaTranslator | Spatial Omics → Spatial Omics | [link](https://doi.org/10.1101/2025.11.15.688644) | [link](https://github.com/donghongyu2020/SpaTranslator) |
| 2025 | **SpaIM: single-cell spatial transcriptomics imputation via style transfer** | Nat. Commun. | SpaIM | Spatial RNA → Enhanced RNA | [link](https://doi.org/10.1038/s41467-025-63185-9) | [link](https://github.com/QSong-github/SpaIM) |
| 2024 | **ENGEP: advancing spatial transcriptomics with accurate unmeasured gene expression prediction** | Genome Biol. | ENGEP | Spatial RNA → Enhanced RNA | [link](https://link.springer.com/article/10.1186/s13059-023-03139-w) | [link](https://github.com/Zhangxf-ccnu/ENGEP) |
| 2021 | **stPlus: a reference-based method for the accurate enhancement of spatial transcriptomics** | Bioinformatics | stPlus | Spatial RNA → Enhanced RNA |  | [link](https://doi.org/10.1093/bioinformatics/btab298) |
| 2020 | **SpaGE: spatial gene enhancement using scRNA-seq** | Nucleic Acids Res. | SpaGE | Spatial RNA → Enhanced RNA | [link](https://academic.oup.com/nar/article/48/18/e107/5909530) | [link](https://github.com/tabdelaal/SpaGE) |
| 2019 | **Gene expression cartography** | Nature | novoSpaRc | scRNA-seq → Spatial RNA | [link](https://www.nature.com/articles/s41586-019-1773-3) | [link](https://github.com/rajewsky-lab/novosparcr) |

---

## 🤝 Contributing

 Contributions are welcome!  
If you know of other relevant papers, code, or datasets, feel free to open an issue or submit a pull request.  

1. Fork this repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request



## 📧 Contact

If you have any questions or suggestions, please contact us through:

- Email: [sm.zhang@smail.nju.edu.cn](mailto:sm.zhang@smail.nju.edu.cn)
- GitHub Issues: [Create Issue](https://github.com/ZZhangsm/Awesome-H-E-to-Spatial-Transcriptomics-Translation/issues)



## 🙏 Acknowledgments

Thanks to all researchers and developers who have contributed to the field of histopathology image generation.

---

⭐ If you find this project useful, please give us a star!
