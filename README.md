# Adaptive Noise-Aware Image Preprocessing (ANAP) for Robust Object Detection Using YOLOv8

## Author

**Engr. Emmanuel Odigie Okohe**  
MSc Artificial Intelligence | Data Engineer | AI Researcher  
BlueOrbit Global Limited, United Kingdom

## Project Overview

This research investigates the impact of image preprocessing techniques on deep learning-based object detection under varying noise conditions.

I developed an Adaptive Noise-Aware Preprocessing (ANAP) framework that automatically estimates image noise intensity and selects an appropriate filtering technique before performing object detection using YOLOv8.

The framework addresses the limitations of conventional fixed-filter preprocessing, where applying the same filtering technique to every image can reduce important visual features and adversely affect detection performance.

## Research Objectives

- Investigate the impact of image filtering on object detection.
- Evaluate Canny edge detection and ORB feature extraction.
- Compare conventional image enhancement techniques.
- Assess image restoration using PSNR and SSIM.
- Develop an automatic noise estimation mechanism.
- Implement an adaptive preprocessing algorithm.
- Evaluate YOLOv8 robustness under increasing Gaussian noise.
- Validate the proposed framework using a separate COCO2017 validation sample.

## Technologies and Libraries

- Python
- OpenCV
- YOLOv8
- PyTorch
- Ultralytics
- NumPy
- Pandas
- Matplotlib
- Scikit-image
- Google Colab
- COCO128 and COCO2017 datasets

## Proposed ANAP Architecture

The proposed framework follows an adaptive decision-making process:

Input Image → Automatic Noise Estimation → Adaptive Filter Selection → Image Preprocessing → YOLOv8 Object Detection → Performance Evaluation

The algorithm selects between unfiltered processing, bilateral filtering and Gaussian filtering according to the estimated noise intensity.

## Experimental Methodology

The research evaluates the following preprocessing techniques:

1. Original or unfiltered images
2. Average filtering
3. Gaussian filtering
4. Median filtering
5. Bilateral filtering
6. Proposed ANAP framework

Performance is evaluated using:

- Precision
- Recall
- F1-score
- mAP50
- mAP50–95
- Peak Signal-to-Noise Ratio (PSNR)
- Structural Similarity Index (SSIM)
- Computational latency

## Experimental Dataset

| Parameter | Value |
|---|---:|
| COCO128 development images | 128 |
| Development object instances | 929 |
| Separate validation images | 200 |
| Validation object instances | 1,525 |
| Validation experimental conditions | 24 |
| Validation image-condition evaluations | 4,800 |

## Experimental Results

The following results represent mAP50 performance on the separate COCO2017 validation sample.

| Technique | Noise 0 | Noise 10 | Noise 25 | Noise 50 |
|---|---:|---:|---:|---:|
| Unfiltered | 56.80% | 54.54% | 38.42% | 17.15% |
| Average | 53.90% | 51.63% | 43.24% | 26.82% |
| Gaussian | 55.48% | 54.30% | 43.31% | 29.50% |
| Median | 51.80% | 50.77% | 40.84% | 24.05% |
| Bilateral | 54.84% | 55.76% | 49.15% | 27.50% |
| Proposed ANAP | 56.99% | 55.76% | 49.15% | 29.56% |

## Key Research Findings

- ANAP achieved a 72.36% relative improvement in mAP50 over unfiltered detection under severe Gaussian noise.
- Detection performance increased from 17.15% to 29.56% under the highest tested noise condition.
- ANAP achieved or matched the highest observed mAP50 across the four tested noise levels.
- Adaptive preprocessing provides a mechanism for selecting filters without prior knowledge of the injected noise level.
- Different noise conditions require different preprocessing strategies.

## Research Contribution

The principal contribution of this research is the development and experimental evaluation of a noise-aware preprocessing framework that integrates automatic noise estimation, adaptive filter selection and deep learning-based object detection.

Rather than modifying or retraining the YOLOv8 architecture, the proposed framework operates at the image preprocessing stage.

## Potential Applications

- Intelligent surveillance systems
- Autonomous vehicles
- Industrial quality inspection
- Smart manufacturing
- Transportation monitoring
- Robotics and machine vision
- AI-driven visual analytics

## Research Limitations

The experiments focus on synthetic Gaussian noise and a pretrained YOLOv8n model. The validation dataset represents a subset of COCO2017 rather than the complete benchmark.

ANAP introduces additional computational overhead, and statistical superiority over the best conventional filtering technique has not yet been established.

## Research Status

- Experimental implementation: Completed
- Comparative evaluation: Completed
- Adaptive algorithm development: Completed
- Separate validation evaluation: Completed
- Academic manuscript: Prepared for author review
- Peer-reviewed publication: Pending

## Future Research

Future work will investigate additional noise distributions, real-world camera environments, larger benchmark datasets, computational optimisation and learning-based adaptive filter selection.

## Citation

Okohe, E. O. (2026). Adaptive Noise-Aware Image Preprocessing for Robust Deep Learning Object Detection: An Experimental Evaluation Using YOLOv8 and COCO Benchmarks. Research manuscript, BlueOrbit Global Limited, United Kingdom.

## Acknowledgements

This research uses the COCO datasets, OpenCV, Ultralytics YOLOv8 and open-source Python libraries.

## Research Keywords

Artificial Intelligence, Computer Vision, Deep Learning, Object Detection, YOLOv8, Adaptive Preprocessing, ANAP, Image Enhancement, Gaussian Noise, OpenCV, Machine Learning, COCO, Visual Analytics.
