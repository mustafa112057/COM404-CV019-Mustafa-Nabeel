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
```

## Results

| Feature Mode | Assignment | Vocab Size (k) | Accuracy (%) |
| :--- | :--- | :---: | :---: |
| SIFT | Hard | 300 | **75.71%** |
| SIFT | Soft | 300 | — |
| Dense SIFT | Hard | 300 | — |
| Dense SIFT | Soft | 300 | — |

### Confusion Matrices

![Confusion Matrix - SIFT Hard](results/cm_sift_hard.png)

![Confusion Matrix - SIFT Soft](results/cm_sift_soft.png)

### Top Confused Class Pairs (Error Analysis)
* **SIFT (Hard Assignment):**
  * `denseresidential -> mediumresidential`: 6
  * `mobilehomepark -> mediumresidential`: 5
  * `golfcourse -> baseballdiamond`: 4
  * `agricultural -> beach`: 3
  * `freeway -> overpass`: 3
* **SIFT (Soft Assignment):**
  * `denseresidential -> mediumresidential`: 5
  * `baseballdiamond -> golfcourse`: 4
  * `storagetanks -> intersection`: 4
  * `tenniscourt -> sparseresidential`: 4
  * `golfcourse -> baseballdiamond`: 3

## Report
* [CV-019_Report_Mustafa_Nabeel (PDF)](report/CV-019_Report_Mustafa_Nabeel.pdf)

## References & Acknowledgments
* **Dataset:** Yang, Y., & Newsam, S., *Bag-Of-Visual-Words and Spatial Extensions for Land-Use Classification*, ACM SIGSPATIAL International Conference on Advances in Geographic Information Systems (UC Merced Land Use Dataset).
