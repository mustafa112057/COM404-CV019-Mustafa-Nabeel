# COM404-CV019-Mustafa-Nabeel

* **Student:** Mustafa Nabeel (مصطفى نبيل)
* **Course:** COM404 — Computer Vision (Fourth Stage, Morning Study)
* **Project Code:** CV-019

## Problem
Classify 21 aerial land-use scene categories (e.g., agricultural, airplane, baseball diamond, beach, buildings, chaparral, dense/medium/sparse residential, forest, freeway, golf course, harbor, intersection, mobile home park, overpass, parking lot, river, runway, storage tanks, and tennis court) using Bag of Visual Words (BoVW) with **SIFT** and **Dense SIFT** descriptors combined with **hard** and **soft** visual word assignment. Success is measured by overall classification accuracy, confusion matrices, and top confused class-pair analysis.

## Dataset
* **Source:** UC Merced Land Use Dataset (`blanchon/UC_Merced` via Hugging Face Datasets).
* **Size & Split:** 21 land-use classes (2,100 images total, 100 images per class).

## How to Run (from a fresh clone)
```bash
git clone [https://github.com/mustafa112057/COM404-CV019-Mustafa-Nabeel.git](https://github.com/mustafa112057/COM404-CV019-Mustafa-Nabeel.git)
cd COM404-CV019-Mustafa-Nabeel
pip install -r requirements.txt
python src/prepare_data.py
python src/train.py
python src/evaluate.py
