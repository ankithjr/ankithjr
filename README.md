# Hi, I'm Ankith Janumpally 👋

**Biomedical Engineer | Medical Imaging Algorithms | C++ / Python | Machine Learning & Computer Vision**

I'm a biomedical engineering graduate student at **Case Western Reserve University**, working at the intersection of **medical image reconstruction, image analysis, and software for clinical imaging systems**. I earned my **B.S. in Biomedical Engineering (Computing Track)** with a **minor in Computer Science** in December 2026 and am pursuing an **M.S. in Biomedical Engineering (Biomedical Imaging)**, expected December 2027.

I enjoy turning imaging research into reliable, practical algorithms—from MRI reconstruction and quantitative cardiac analysis to segmentation and medical computer vision. I'm particularly interested in **image-guided interventions and surgical robotics**.

[**LinkedIn**](https://www.linkedin.com/in/ankith-janumpally/) · [**Email**](mailto:Ankithjr@gmail.com) · [**GitHub Projects**](https://github.com/ankithjr?tab=repositories)

## Experience

**GE HealthCare — MR Reconstruction Software Engineering Intern** · May–Aug 2026  
- Worked on production **C++ MRI reconstruction** software, improving processing flow by moving phase-shifting operations upstream.
- Investigated and resolved **phase-chop artifacts** through reconstruction-pipeline debugging and analysis.
- Validated changes with MRI engineers for compatibility with a clinical imaging software pipeline.

**Cleveland Clinic — Cardiovascular Innovation Research Center** · Aug 2024–present  
- Developed a **cardiac MRI wall-thickness quantification** algorithm using distances between segmented myocardial boundaries.
- Co-developed rule-based **hypertrophic cardiomyopathy (HCM) diagnostic-support** logic using wall thickness and left ventricular mass index.
- Benchmarked imaging-analysis pipelines for execution time and computational efficiency.

## Featured Projects

### [Polyp Segmentation — nnU-Net, nnWNet & Prediction Fusion](https://github.com/ankithjr/nnwnet-polyp-segmentation)
**Python · PyTorch · nnU-Net · nnWNet · Segmentation Evaluation**

- Evaluated **1,000 Kvasir-SEG endoscopic images** using matched **five-fold cross-validation**.
- Implemented **equal-weight, scalar-weighted, and confidence-gated** prediction-level fusion.
- Achieved **0.9015 mean Dice** and **10.9% lower mean HD95** compared with standalone nnWNet using equal-weight fusion.
- Analyzed paired statistical significance, polyp-size subgroups, and cases where ensemble predictions improved or degraded segmentation.

### [Brain Glioma MRI Segmentation & WHO Grade Prediction](https://github.com/ankithjr/brain-mri-tumor-segmentation-and-grade-prediction)
**Python · PyTorch · 3D nnU-Net · 3D CNN**

- Built a two-stage pipeline integrating **3D MRI tumor segmentation** with **CNN-based WHO grade prediction**.
- Evaluated on patient-disjoint data, achieving **0.8438 mean foreground Dice** and **80.0% held-out grading accuracy**.
- Assessed segmentation and classification performance separately to characterize model reliability.

### [3D Hepatic Vessel & Tumor Segmentation](https://github.com/ankithjr/hepatic-vessel-tumor-segmentation)
**Python · PyTorch · nnU-Net · clDice · CT**

- Developed and evaluated a **3D nnU-Net** with a vessel-specific topology-aware **clDice loss**.
- Used **303 annotated CT volumes**, reserving **61 cases** for independent holdout evaluation.
- Improved mean foreground Dice from **0.6514 to 0.6536** while studying anatomical vessel connectivity.

## Technical Skills

| Focus | Tools and methods |
| --- | --- |
| **Programming & Software** | C++, Python, MATLAB, Java, R, Git, Linux, Qt, GUI development |
| **Medical Imaging** | MRI reconstruction, CT/MRI image processing, segmentation, registration, DICOM, NIfTI |
| **Machine Learning & Vision** | PyTorch, OpenCV, nnU-Net, CNNs, vision transformers, prediction fusion, model evaluation |
| **3D Imaging & Visualization** | VTK, 3D Slicer, ITK-SNAP, volumetric visualization |
| **Research & Compute** | NumPy, scientific computing, GPU/HPC workflows, quantitative validation |

## Interests

**Medical imaging algorithms · MRI reconstruction · Computer vision for surgery · Image-guided interventions · Surgical robotics**

I'm interested in **Summer 2027 internship opportunities** in medical imaging R&D, clinical imaging software, surgical computer vision, and robotics perception.
