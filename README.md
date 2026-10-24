# Hi, I'm Ankith Janumpally

**Biomedical Engineering · Medical Imaging · Machine Learning**

I'm a biomedical engineering student at **Case Western Reserve University**, pursuing a BS in Biomedical Engineering (May 2027) and an MS (expected December 2027), with a minor in Computer Science. My interests center on medical image reconstruction, segmentation, and imaging software for image-guided interventions and surgical robotics.

During my **Summer 2026 MR Engineering internship at GE HealthCare**, I worked on C++ image reconstruction software, focusing on speed and accuracy.

## Featured Projects

### [Hepatic Vessel & Tumor Segmentation](https://github.com/ankithjr/hepatic-vessel-tumor-segmentation)

A 3D CT segmentation pipeline using **nnU-Net v2** and a custom vessel-specific **clDice loss**.

- Used **303 CT volumes**, with **61 cases** reserved for independent holdout evaluation.
- Compared the baseline and topology-aware model under the same architecture, data split, and training settings.
- Improved mean foreground Dice from **0.6514 to 0.6536**, with per-case error analysis and qualitative comparisons.
- Trained on an RTX 2080 Ti using **SLURM/HPC**.

### [Brain MRI Tumor Segmentation & Grade Prediction](https://github.com/ankithjr/brain-mri-tumor-segmentation-and-grade-prediction)

**In development:** a multisequence MRI project using **UCSF-PDGM** to segment diffuse gliomas and predict CNS WHO grade.

- Currently working on data acquisition and validation; the PyTorch/GPU environment is verified.
- Planning patient-disjoint evaluation, class-imbalance handling, and reproducible segmentation and classification experiments.
- Model training and evaluation results are forthcoming.

## Technical Skills

| Area | Tools & Experience |
| :--- | :--- |
| Programming | Python, C++, MATLAB |
| Deep Learning | PyTorch, nnU-Net, 3D medical image segmentation |
| Medical Imaging | MRI reconstruction, CT/MRI processing, segmentation, registration, DICOM, 3D Slicer |
| Scientific Computing | NumPy, SciPy, pandas, scikit-learn, NiBabel, Matplotlib |
| Development & Compute | Git/GitHub, Linux, SLURM, CUDA-enabled GPU workflows |

## What I'm Working Toward

I'm interested in building reliable imaging algorithms and software that support diagnosis and intervention—from MRI reconstruction and medical computer vision to surgical perception and navigation.

**Seeking US-based Summer 2027 internships** in medical imaging algorithms, medical AI, and surgical robotics imaging.
