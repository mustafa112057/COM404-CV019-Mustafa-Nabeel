# COM404-CV019-Mustafa-Nabeel

* **Student:** Mustafa Nabeel (مصطفى نبيل)
* **Course:** COM404 — Computer Vision (Fourth Stage, Morning Study)
* **Project Code:** CV-019

## Problem
Classify aerial land-use scenes across 21 classes using local feature extraction and Bag of Visual Words (BoVW) with **SIFT** and **Dense SIFT** descriptors combined with **hard** and **soft** assignment.

## Dataset
* **UC Merced Land Use Dataset:** 2,100 images across 21 classes (100 images per class).

## Results & Pipeline
* `src/`: Contains data preparation, SIFT/Dense SIFT feature extraction, training, and evaluation scripts.
* `results/`: Contains confusion matrices (`cm_*.png`) and top confused class pairs (`top_confused_*.txt`).
* `report/`: Contains the final technical report (`report.pdf`).

### Current Accuracy Summary
* **SIFT (Hard Assignment):** 75.71%
