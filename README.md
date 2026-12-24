# ML 309 — Customer Segmentation on the Online Retail Dataset

Machine Learning course project — Helwan National University, Faculty of Computers and Information Technology, Data Science, Fall 2026/2027.

We segment the customers of a UK online gift retailer by how they buy. The data is the UCI Online Retail dataset: 541,909 transaction lines in 8 columns, December 2010 to December 2011, and it is messy — rows with no customer ID, cancelled and returned invoices, negative quantities and prices, exact duplicates. The notebooks clean it, build RFM features (Recency, Frequency, Monetary, plus average order value and total items), scale them, and compare clustering algorithms: K-Means, Agglomerative, DBSCAN, Gaussian Mixture and Birch, with newer variants (DBSCAN++, HDBSCAN, MiniBatch K-Means) as a bonus. After cleaning, 392,692 transactions remain for 4,338 customers. The last part compares every model on silhouette and Davies-Bouldin, picks the final one, profiles the segments, and adds a small GUI that predicts the segment of a new customer from five inputs.

## Team

| # | Name | Major | Part |
| --- | --- | --- | --- |
| 1 | Mohamed Hussein Gomaa Hussein (محمد حسين جمعه حسين) | Data Science | Part 6 — Model evaluation, GUI and MiniBatch K-Means |
| 2 | Mohamed Essam Sadek Abdelhamid (محمد عصام صادق عبدالحميد) | Data Science | To be filled by the member |
| 3 | Abdullah Hamada Thabet Ahmed (عبدالله حماده ثابت احمد) | Data Science | To be filled by the member |
| 4 | Abdelaziz Ahmed Aziz Sanousi (عبدالعزيز احمد عزيز سنوسي) | Data Science | To be filled by the member |
| 5 | Basant Saleh Abdelsayed Riyad (بسنت صالح عبدالسيد رياض) | Data Science | To be filled by the member |
| 6 | Mariam Mohamed Mahmoud Mohamed (مريم محمد محمود محمد) | Data Science | To be filled by the member |

Names are transliterated from the course cover sheet; the Arabic spelling is the one on the sheet. Each member fills in their own part when they open their pull request.

## How the work is split

| Part | Topic | Notebook |
| --- | --- | --- |
| 1 | Dataset selection and justification, exploratory data analysis, K-Means | `notebooks/part-1-*.ipynb` |
| 2 | Data cleaning (missing values, duplicates, returns, outliers), Agglomerative clustering | `notebooks/part-2-*.ipynb` |
| 3 | Feature engineering, DBSCAN and the newer density-based methods (DBSCAN++, HDBSCAN) | `notebooks/part-3-*.ipynb` |
| 4 | Pre-processing and scaling, Gaussian Mixture | `notebooks/part-4-*.ipynb` |
| 5 | Hyperparameter tuning with GridSearchCV, Birch | `notebooks/part-5-*.ipynb` |
| 6 | Model evaluation and comparison, customer personas, the GUI, MiniBatch K-Means | `notebooks/part-6-evaluation-gui-minibatch.ipynb` |

Each member owns one notebook and uploads it through a fork and a pull request. `docs/contributions.md` has the table of who owns which part.

## How the parts map to the marking scheme

| Cover-sheet item | Points | Covered in |
| --- | --- | --- |
| GitHub teamwork (commits, branches, pull requests) | 3 | Every part — each member's own branch and pull request |
| Dataset selection (large, real-world, messy) | 3 | Part 1 |
| Data cleaning and pre-processing | 6 | Part 2 (cleaning), Parts 3 and 4 (feature engineering, encoding and scaling) |
| Training all studied models and justifying the best choice | 6 | Parts 1–5 each train one algorithm; Part 6 compares them all and selects the final model |
| GridSearchCV / hyperparameter tuning | 3 | Part 5 |
| Evaluation using the right metrics | 3 | Part 6 |
| Individual discussion | 6 | Each member on their own part |
| B1 — Newer model versions (bonus) | +3 | Part 3 (DBSCAN++, HDBSCAN), Part 6 (MiniBatch K-Means) |
| B2 — Simple app / GUI (bonus) | +2 | Part 6 |

## Repository layout

```
notebooks/    one notebook per member
docs/         contributions.md — who wrote which part
CONTRIBUTING.md
README.md
```

## Notes on the notebooks

- Every notebook repeats the shared setup cells (imports, loading the dataset, cleaning, RFM features, scaling) so each one runs from top to bottom on its own. Only the member's own part changes between notebooks. The repetition is deliberate.
- The dataset is not in this repository. Download `online_retail.csv` from the UCI page and put it beside the notebook, or let the load cell ask for the file when the notebook runs in Google Colab.
- Python 3 with pandas, NumPy, scikit-learn, matplotlib, seaborn, scipy, hdbscan and ipywidgets.

## Dataset

Online Retail — UCI Machine Learning Repository: https://archive.ics.uci.edu/dataset/352/online+retail
