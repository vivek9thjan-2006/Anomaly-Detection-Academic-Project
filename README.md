# Identifying Outlier Reviewers on TripAdvisor

### 👥 Team: Neural Nexus
1. **Ranit Ghosh**
2. **Rittik Das**
3. **Soumyadeep Das**
4. **Vivek Majumder**

---

## 📌 Project Overview
User reviews shape consumer trust and venue visibility, but manual auditing does not scale. This unsupervised project flags users whose average ratings (museum, park, restaurant, nightlife) deviate strongly from the majority, to prioritise accounts for **human review**.

An outlier is not proof of fraud. It may be a spammer, an extreme rater or a genuine niche reviewer.

**Methods:** Isolation Forest, DBSCAN, Local Outlier Factor (cross-check) and PCA (visualisation).

---

## 📂 Project Structure

```
TripAdvisor-Outlier-Reviewers/
│
├── data/
│   └── tripadvisor_reviews.csv      <- 980 users x 4 category ratings
├── outputs/                         <- Created by the notebook (not committed)
│   └── user_risk_scores.csv
├── models/                          <- Created by the notebook (not committed)
│   └── outlier_model.joblib
├── outlier_reviewers.ipynb          <- Executed notebook: EDA, detection, evaluation, scoring
├── .gitignore
├── requirements.txt
└── README.md
```

---

## ⚙️ Environment Setup & Execution

```powershell
# 1. Create the virtual environment
python -m venv .venv

# 2. Activate it (Windows PowerShell)
.\.venv\Scripts\Activate.ps1

# 3. Upgrade packaging tools
python -m pip install --upgrade pip setuptools wheel

# 4. Install project dependencies
python -m pip install -r requirements.txt

# 5. Open the notebook, then run all cells
jupyter notebook outlier_reviewers.ipynb
```

On macOS or Linux, activate with `source .venv/bin/activate`.

---

## 📊 Key Results

| Item | Result |
|------|--------|
| Isolation Forest flags (5% assumed) | 49 users |
| DBSCAN noise points | 66 users |
| Flagged by both (**High** tier) | 41 users |
| Flagged by one (**Medium** tier) | 33 users |
| Isolation Forest stability across 10 seeds (Jaccard) | 0.899 |

### Injected-profile test (10 artificial accounts per pattern, 20 repeats)

| Pattern | Isolation Forest | DBSCAN |
|---------|------------------|--------|
| All very high | 100% | 0% |
| All very low | 89% | 0% |
| Polarised | 100% | 100% |
| Uniform random | 88% | 94% |

---

## 🔍 Key Insight
DBSCAN caught groups of 3 or 5 identical-looking extreme accounts but **missed groups of 10, 20 and 40**, because a large enough group forms its own dense cluster. Isolation Forest caught all of these group sizes. Coordinated accounts should therefore not be checked with DBSCAN alone.

## ⚠️ Limitations
- No labels, so real precision and recall are unknown.
- No review counts, text or timestamps.
- Results depend on the contamination value and DBSCAN settings.
- Flags should never penalise an account automatically.

## 🚀 Future Work
Review volume and timing features, text analysis and learning from moderator feedback.
