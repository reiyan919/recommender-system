# 🎬 Movie Recommender System

Collaborative filtering with SVD matrix factorization on the MovieLens 1M dataset.

![Python](https://img.shields.io/badge/Python-3.12-blue) ![Method](https://img.shields.io/badge/Method-SVD-purple) ![RMSE](https://img.shields.io/badge/RMSE-0.9634-green) ![Precision](https://img.shields.io/badge/Precision@10-0.3665-green)

---

## 📌 Overview

A movie recommendation engine built with collaborative filtering. It applies SVD (Singular Value Decomposition) to factorize the user-item rating matrix, filters already-watched movies before recommending, and serves personalized Top-N recommendations per user via a simulated Flask REST API.

---

## 📊 Dataset

| Property | Value |
|---|---|
| Source | MovieLens 1M (GroupLens) |
| Ratings | 1,000,209 |
| Users | 6,040 |
| Movies | 3,706 |
| Train / Test split | 80% / 20% (random_state=42) |
| Matrix sparsity | ~95.5% |

---

## ⚙️ Methodology

1. Load and preprocess MovieLens 1M (ratings, movies, users)
2. Quality check — remove nulls and duplicates
3. Encode user/movie IDs to contiguous matrix indices
4. Build sparse user-item matrix from train set only
5. Demean matrix per user (subtract each user's mean rating)
6. Apply truncated SVD — tune k over [10, 20, 30, 50]
7. Reconstruct predicted rating matrix
8. Filter already-rated movies before recommending
9. Evaluate RMSE, Precision@10, NDCG@10 on test set

---

## 📈 Results

| Metric | Value |
|---|---|
| RMSE (k=20) | **0.9634** |
| Precision@10 | **0.3665** |
| NDCG@10 | **0.6666** |

### RMSE by latent factors (k)

| k | RMSE |
|---|---|
| 10 | 0.9686 |
| **20** | **0.9634 ← best** |
| 30 | 0.9642 |
| 50 | 0.9682 |

---

## 🎯 Sample Recommendations — User 1

| Title | Genre | Predicted ★ |
|---|---|---|
| Forrest Gump (1994) | Comedy·Romance·War | 4.51 |
| Toy Story 2 (1999) | Animation·Children's | 4.42 |
| Braveheart (1995) | Action·Drama·War | 4.40 |
| Jurassic Park (1993) | Action·Adventure·Sci-Fi | 4.39 |
| Groundhog Day (1993) | Comedy·Romance | 4.36 |

---

## 🗂️ Project Structure

```
movie-recommender/
├── data/                  # MovieLens 1M raw files (.dat)
├── notebooks/
│   └── rs-1m.ipynb        # Full pipeline notebook
├── requirements.txt
└── README.md
```

---

## 🚀 How to Run

```bash
# 1. Clone the repo
git clone https://github.com/your-username/movie-recommender

# 2. Install dependencies
pip install -r requirements.txt

# 3. Open the notebook
jupyter notebook notebooks/rs-1m.ipynb

# 4. Run all cells top to bottom (Restart & Run All)
```

---

## 📦 Requirements

```
numpy
pandas
scipy
scikit-learn
flask
```

---

## 🔮 Future Improvements

- Add ALS (Alternating Least Squares) for comparison
- Incorporate content-based filtering (hybrid model)
- Deploy as a real REST API with FastAPI
- Add coverage and diversity metrics
- Build a simple web UI for interactive recommendations

---

*Built by Rayan — Master's in Management and Analysis of Massive Data*
