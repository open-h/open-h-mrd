<div align="center">

# Welcome to Open-H MRD!

[![Website](https://img.shields.io/badge/Open--H-Website-0A66C2?style=for-the-badge&logo=googlechrome&logoColor=white)](https://www.open-h.org/)
[![Discord](https://img.shields.io/badge/Discord-Join%20our%20community-7289DA?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/HFfvu3yjNT)
[![RFP](https://img.shields.io/badge/RFP-Review_Here-FBCEB1?style=for-the-badge&logo=files&logoColor=white&labelColor=gray)](https://github.com/open-h/open-h-mrd/blob/main/assets/static/Open-H-MRD-request-for-proposals.pdf)
[![RFP Submission Form](https://img.shields.io/badge/RFP-Submission_Form-FF4500?style=for-the-badge&logo=googleforms&logoColor=white&labelColor=gray)](https://forms.gle/jMvhK2oV3pQtEcj38)

</div>

![Open-H-MRD Initiative](https://github.com/open-h/open-h-mrd/blob/main/assets/static/open-h-mrd-logo.png)

> [!NOTE]
> **This repository is a WIP. Please check back regularly for updates.**

## Introduction

With its ability to show tissue structure and function without the use of ionizing radiation, magnetic resonance imaging (MRI) is an indispensable diagnostic modality: every year roughly 100-150 million MRI scans are performed globally. However, MRI scans take time and use expensive equipment, leading to reduced diagnostic utility and accessibility.

Artificial intelligence (AI) has been shown to improve image reconstruction and allow faster scanning. AI can provide higher quality image reconstruction with fewer measurements, reconstruction from noisier measurements, or the measurement and extraction of image features through learning disease signatures directly in the raw data space. However, AI modelsrequire training data with strong representation across patients (sex, ethnicity, age, disease), anatomies, scan methods, and scanners.
Open-H-MRD aims to aggregate and distribute raw MRI (multicoil k-space signal) data (MRD) in a large, searchable repository with open, commercially usable terms. Through the development and open distribution of Open-H-MRD, we will enable the development of models that can impact patient care. It is critical that companies and research institutions be able to use Open-H-MRD data, then apply and distribute the models developed. This request for proposals (RFP) calls for measured MRI k-space signals, along with calibration data and optional enrichments including clinical metadata. 

NVIDIA sponsors Open-H-MRD by pre-processing all submissions as needed, enabling open search and access to the dataset, and providing example model weights and training code on project completion.

We believe that researchers will leverage the Open-H-MRD dataset to train and compare:
- Foundation models in raw data space: models that researchers can adapt to several tasks
- Reconstruction models: models that construct images from raw data
- Methods to decrease scan time, improve signal-to-noise ratio (SNR), and mitigate motion or other artifacts
- Methods to estimate tissue properties or extract features from the images (e.g., segment anatomical structures, measure volumes, or detect scar tissue) directly from raw signal data or reconstructed images.

## 📣 Updates

- 🎉 **Dec 11 2026**: The [Open-H-MRD RFP](https://github.com/open-h/open-h-mrd/blob/main/assets/static/Open-H-MRD-request-for-proposals.pdf) and [RFP Submission Form](https://forms.gle/jMvhK2oV3pQtEcj38) are live!

## Get Help & Connect

- 💬 **Join our Discord server**: [https://discord.gg/HFfvu3yjNT]([[tbd](https://discord.gg/HFfvu3yjNT)]) - Connect with other contributors, ask questions, and share your progress
- 🐛 **Report Issues**: Open an [issue](https://github.com/open-h/open-h-mrd/issues) in this GitHub repository for bugs or feature requests
- 📧 **Direct Support**: Reach out through Discord for immediate assistance

<div align="center">

# Data Guidelines and Tools

</div>

## 📊 Data Formatting: Overview

We accept data in [ISMRMRD/MRD](https://github.com/ismrmrd) format.

## 📋 Data Requirements

The minimum requirement for a dataset submission is raw (single- or multi-coil) k-space data with calibration data and optional enrichment (see below), confirmed to be fully anonymized and approved for release under a permissive license (e.g. OpenMDW 1.1). Though we will consider custom licenses on a case-by-case basis.

Contributors can propose datasets of any sample size and makeup. However, we strongly encourage the submission of datasets that have enough samples to train models (usually hundreds) and that were acquired with sequences that are in broad use. The steering committee will take this into consideration when evaluating proposals.

Each dataset may cover one or more anatomies. Example anatomies and scan types include but are not limited to: 

| Anatomy | Examples of scans |
| :--- | :---: |
| Brain | T1, T2, fluid-suppressed, diffusion, perfusion, functional, and susceptibility scans |
| Head and neck, with eyes and inner ear | T1, T2, diffusion, and contrast-enhanced scans |
| Spine and spinal cord | T1, T2, fat-suppressed, and diffusion scans |
| Joints, bones, muscles, and peripheral nerves | Proton-density, T1, T2, fat-suppressed |
| Heart | Cine sequences for cardiac anatomy and function. Flow, myocardial perfusion, myocardial tissue mapping (T1, T2, T2*), fat water separated imaging, and late gadolinium enhancement. |
| Blood vessels | Angiography and flow measurements |
| Breast | T1, T2, diffusion, and dynamic contrast enhancement |
| Lungs and chest | Structural, ventilation, perfusion, and respiratory motion scans |
| Liver, pancreas, kidneys, and adrenal glands | T1, T2, diffusion, fat and iron measurements, and dynamic contrast enhancement |
| Bowel and bile ducts | Enterography, cholangiography, and motion scans |
| Pelvis, with prostate, uterus, and ovaries | T1, T2, diffusion, and dynamic contrast enhancement |
| Fetus and placenta | T2, diffusion, and motion scans |
| Whole body | Structural, fat-water, and diffusion scans |

We welcome proposals from all field strengths and vendors. Fully sampled, and undersamples/accelerated acquisitions are within scope.
- Fully sampled means that the scanner acquired all k-space locations necessary for the specified field of view and resolution.
- **For undersampled or accelerated acquisitions, the submission should indicate a known method that could be used for reconstructing images from the data.** For example, clarify whether an undersampled acquisition can be reconstructed with parallel imaging techniques like GRAPPA or SENSE.

Refer to our Dataset README Template for desired dataset README structure.

## 🔧 Additional Fields

**Strongly Encouraged**: All relevant calibration scans for the dataset. Optimal reconstruction often relies on the availability of noise measurements, coil sensitivity maps, and other calibration data. Please describe what calibration data are available for the submission. We also ask that submissions include as much metadata (scan parameters, etc.) as possible while ensuring that the data are completely anonymized.

**Optional Enrichments**: Associated images, demographics, and clinical labels, such as age, gender, disease findings, tissue outlines, accompanying radiology reports (so long as they are anonymized), and clinical measurements, are also in scope. Clinical labels are not easily represented in typical raw data format, but can be delivered as associated metadata.

## ✅ Best Practices

TBD

## 🔄 Conversion Examples

For converting to ISMRMRD, refer to the [ISMRMRD GitHub Org](https://github.com/ismrmrd), where you will find SDKs and conversion tools.

## 📚 Additional Resources

- For examples of attaching clinical labels to raw data, refer to the [FastMRI+ GitHub Repo](https://github.com/microsoft/fastmri-plus).
- For general discussion or questions, join our [Discord server](https://discord.gg/HFfvu3yjNT).

## 🕐 Tentative Timeline

| Milestone | Target Date |
| :--- | :---: |
| RFP Release | Dec 9, 2026 |
| RFP Submissions Close | February 19, 2027 |
| Sample Data Submissions Close | March 19, 2027 |
| Dataset Submissions Close | April 19, 2027 |
| Data, model, and software release | May 13, 2027 |

## 🤝 Contributing

TBD

### ✅ Dataset Validation

TBD
