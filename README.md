<div align="center">

# Welcome to Open-H MRD!

[![Website](https://img.shields.io/badge/Open--H-Website-0A66C2?style=for-the-badge&logo=googlechrome&logoColor=white)](https://www.open-h.org/)
[![Discord](https://img.shields.io/badge/Discord-Join%20our%20community-7289DA?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/HFfvu3yjNT)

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

TBD

## Get Help & Connect

- 💬 **Join our Discord**: [https://discord.gg/HFfvu3yjNT]([[tbd](https://discord.gg/HFfvu3yjNT)]) - Connect with other contributors, ask questions, and share your progress
- 🐛 **Report Issues**: Open an issue in this GitHub repository for bugs or feature requests
- 📧 **Direct Support**: Reach out through Discord for immediate assistance

<div align="center">

# Data Guidelines and Tools

</div>

## 📊 Data Formatting: Overview

TBD

## 📋 Data Requirements

TBD

## 🔧 Additional Fields

TBD

### Splits

TBD

### Healthcare-Specific Features

TBD

## ✅ Best Practices

TBD

### Dataset Dimensions for Diversification

TBD

### Recovery Examples

TBD

#### 📹 Example Video: Recovery Demonstrations

TBD

## 🔄 Collection Examples

TBD

### Processing Data Streams

TBD

### Post-Processing for Time Synchronization

TBD

## 🔄 Conversion Examples

TBD

### HDF5 to LeRobot Conversion

TBD

### Zarr to LeRobot Conversion

TBD

### DVRK Dataset Conversion

TBD

### ⚡ Performance Optimization

TBD

## 📚 Additional Resources

TBD

## 🤝 Contributing

TBD

### ✅ Dataset Validation

TBD
