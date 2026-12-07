# TerraDG

[![TGRS](https://img.shields.io/badge/IEEE%20TGRS-2026-00498b?style=for-the-badge&logo=ieee&logoColor=white)](https://doi.org/10.1109/TGRS.2026.3757633)

> ## 🎉 News
> **Our paper "Adaptive Language Guidance and Cross-View Consistency for Cross-Regional Terraced Field Segmentation" has been published in the *IEEE Transactions on Geoscience and Remote Sensing (TGRS)* (2026).**
>
> DOI: [10.1109/TGRS.2026.3757633](https://doi.org/10.1109/TGRS.2026.3757633)

---

**Adaptive Language Guidance and Cross-View Consistency for Cross-Regional Terraced Field Segmentation**

TerraDG is a cross-regional terraced field segmentation framework that combines **Terrace-Aware Prompt Learning (TAPL)** and **Cross-View Consistency Learning (CVCL)**: TAPL aggregates image-adaptive class prompts from a fixed text library to guide mask prediction and align pixel features with category semantics, while CVCL enforces consistency between the original source view and an appearance-perturbed view at both the pixel–text matching and segmentation prediction levels, improving robustness to cross-regional appearance shifts at test time.

## 📊 Benchmark Datasets

TerraDG is evaluated on the four regional subsets of [GTPBD-China](https://huggingface.co/datasets/wxqzzw/GTD) (Northeast, East China, Southwest, Northwest; 22,740 image–label pairs):

- [GTPBD](https://huggingface.co/datasets/wxqzzw/GTD)
- [FHAPD](https://github.com/HBGNet/HBGNet)

## 🚜 Code Release

We are finalizing the codebase and documentation.
Full source code will be open-sourced here soon.

## 📖 Citation
