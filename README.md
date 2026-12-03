# X-Sentiment-Analyzer

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1M-rAW9bjbpdXhU4pJyEuPn4L90JUZ2sL?usp=sharing)

A Python Jupyter Notebook project that performs sentiment analysis on tweets and custom text inputs using **NLTK's VADER** (`SentimentIntensityAnalyzer`) and **Pandas**.

---

## Features

- **Automatic Lexicon Setup**: Checks locally for NLTK's `vader_lexicon` and downloads it only if missing.
- **Batch Tweet Analysis**: Evaluates a curated set of sample tweets using a Pandas `DataFrame` and prints a sentiment distribution summary (`Positive`, `Negative`, `Neutral`).
- **Interactive CLI Analyzer**: Menu-driven loop that lets you enter custom sentences in real time and view instant sentiment classifications.

---

## Tech Stack

- **Python 3.11+**
- **NLTK** (`nltk.sentiment.vader`)
- **Pandas**
- **Jupyter Notebook**

---

## Project Structure

```text
X-Sentiment-Analyzer/
├── Twitter_Sentiment_Analysis.ipynb   # Main notebook with VADER setup, batch analysis, and interactive menu
└── README.md                          # Project documentation
```

Getting Started
1. Clone the Repository
```
git clone [https://github.com/RoshanSpectrum/X-Sentiment-Analyzer.git](https://github.com/RoshanSpectrum/X-Sentiment-Analyzer.git)
cd X-Sentiment-Analyzer
```
2. Install Dependencies
```
pip install nltk pandas jupyter
```

3. Run the Notebook

Open Twitter_Sentiment_Analysis.ipynb in VS Code or Jupyter Notebook, run all cells in order, and use the interactive menu:
```
1 — Analyze sample tweets and display the sentiment summary table.

2 — Enter custom text interactively (type quit to return to the main menu).

3 — Exit the program.
```

## How Classification Works

VADER computes a normalized `compound` polarity score between `-1.0` (most negative) and `+1.0` (most positive), mapped to three sentiment labels:

| Compound Score | Sentiment |
| :--- | :--- |
| `>= 0.05` | **Positive** |
| `-0.05` to `0.05` | **Neutral** |
| `<= -0.05` | **Negative** |
