# 📊 Amazon Product Reviews: Sentiment & Emotion Analysis

[![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![NLP](https://img.shields.io/badge/NLP-VADER%20%7C%20NRCLex-2ecc71)]()

An end-to-end Natural Language Processing (NLP) pipeline built for the **CodeAlpha Data Analytics / Machine Learning Internship**. This project analyzes **1,465 Amazon India product listings and customer reviews** to classify sentiment polarity, extract underlying human emotions, uncover category-level trends, and translate text patterns into actionable marketing and product recommendations.

---

## 🎯 Project Objectives
1. **Sentiment Classification:** Categorize customer review text into `Positive`, `Neutral`, or `Negative` sentiment using rule-based NLP (**VADER**).
2. **Lexicon-Based Emotion Detection:** Identify granular emotional affects (`Anticipation`, `Trust`, `Surprise`, `Joy`, `Anger`, `Fear`, `Sadness`, `Disgust`) using the **NRC Emotion Lexicon (`NRCLex`)**.
3. **Multi-Field Text Processing:** Combine product review titles and full review bodies, handling emojis, URLs, and category hierarchies.
4. **Trend & Keyword Discovery:** Compare NLP sentiment scores against numerical star ratings and extract key phrase drivers via **TF-IDF**.
5. **Business Strategy Insights:** Deliver data-backed recommendations for marketing messaging, quality assurance, and customer support.

---

## 📂 Repository Structure
```text
CodeAlpha_Sentiment_Analysis/
├── Data/
│   └── amazon.csv                 # Raw dataset (1,465 Amazon product records)
├── sentiment_analysis.ipynb       # Main interactive Jupyter Notebook with full analysis & plots
├── requirements.txt               # Exact Python dependencies for reproducibility
├── .gitignore                     # Excludes virtual environment (venv/) and raw zip archives
└── README.md                      # Project documentation & executive summary
```

---

## 🛠️ Tech Stack & Libraries
* **Data Manipulation:** `pandas`, `nltk`
* **Text Preprocessing:** `re`, `emoji`
* **Sentiment & Emotion NLP:** `vaderSentiment`, `NRCLex`, `textblob`
* **Feature Extraction:** `scikit-learn` (`TfidfVectorizer`)
* **Visualization:** `matplotlib`, `seaborn`, `wordcloud`

---

## 📈 Key Findings & Business Insights

### 1. Sentiment & Emotion Breakdown
* **Sentiment Distribution:** **96.52%** Positive | **3.34%** Negative | **0.14%** Neutral.
* **Dominant Emotions:** Customer feedback is driven primarily by **Anticipation** and **Trust**, followed by **Surprise** and **Joy**.

### 2. Category Performance (Top Verticals)

| Main Category | Total Products | Avg. Star Rating | Avg. VADER Score | Positive % |
| :--- | :---: | :---: | :---: | :---: |
| **Electronics** | 526 | 4.08 | 0.90 | 96.58% |
| **Computers & Accessories** | 453 | 4.15 | 0.91 | 97.13% |
| **Home & Kitchen** | 448 | 4.04 | 0.87 | 95.76% |
| **Office Products** | 31 | 4.31 | 0.88 | 96.77% |

### 3. Strategic Takeaways
* **Rating vs. Text Mismatches:** Even products rated `3.8–4.5` stars exhibit severe negative compound outliers (`-0.75` to `-1.00`), showing that single hardware failures or bad support experiences can pull overall review text negative despite high average star ratings.
* **Marketing Focus:** Positive TF-IDF drivers (`"quality"`, `"cable"`, `"charging"`, `"price"`, `"easy"`) paired with high **Trust** scores show buyers value reliability and affordability—ideal themes for ad copy.
* **Product QA & Support:** Negative TF-IDF drivers (`"working"`, `"tv"`, `"bad"`, `"service"`, `"battery"`) pinpoint exact areas where engineering QA and faster warranty replacements can reduce churn.

---

## 🚀 How to Run Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com/<your-username>/CodeAlpha_Sentiment_Analysis.git
   cd CodeAlpha_Sentiment_Analysis
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python -m venv venv
   # On Windows:
   venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the Notebook:**
   Open `sentiment_analysis.ipynb` in **VS Code** or **Jupyter**, select the `venv` Python kernel, and run all cells.
