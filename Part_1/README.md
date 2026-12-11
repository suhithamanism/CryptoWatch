Part 1 – Python Foundations & Data Structures

Project Overview

CryptoWatch is a Python-based project that cleans cryptocurrency price and social media post data and builds a rule-based sentiment scorer.

Important: All dataset records are synthetic. They do not represent real cryptocurrency prices, accounts, or market sentiment.

Dataset Files

- coins.csv
- prices_daily.csv
- posts.csv
- modifiers.csv
- sentiment_lexicon.csv

Requirements

- Python 3
- Google Colab
- pandas

Install dependencies:

pip install -r requirements.txt

How to Run

1. Open "cryptowatch_part1.ipynb" in Google Colab.
2. Upload or access the dataset files from the "data/" folder.
3. Run all notebook cells from top to bottom.
4. Check the output and validation results.

Data Cleaning Summary

Price Data

Operation| Count
Original rows| 4,341
Duplicate rows removed| 30
High/low corrections| 8
Unit errors rescaled| 5
Unusual rows dropped| 2
Stale/zero-volume rows removed| 11
Final clean rows| 4,298

Post Data

Operation| Count
Original posts| 33,904
Missing/failed timestamps| 12
Exact duplicates removed| 501
Near duplicates removed| 975
Final posts| 32,428
Bot-like posts| 3,750
Flagged accounts| 344

Missing Days

- Expected calendar days: 546
- Missing coin-days: 70
- Common valid dates across all 8 coins: 478

Sentiment Analysis

A custom rule-based sentiment scorer was developed using a dictionary, negation rules and intensifiers.

- Starter lexicon entries: 67
- Extended lexicon entries: 77
- Coverage before extension: 17.16%
- Coverage after extension: 24.78%

Sentiment Distribution

Label| Posts
Positive| 9,491
Neutral| 16,531
Negative| 6,406

Design Decisions

- Duplicate prices: kept the last row for each symbol and date.
- Duplicate posts: kept the first exact post ID.
- Near duplicates: removed repeated text and coin combinations within 15 minutes.
- Missing volume values were preserved as unknown.
- Bot-like accounts were flagged using account age below 60 days and followers below 150.
- Sentiment was calculated using a transparent dictionary-based method.

Limitations

The dataset is synthetic and the sentiment scorer is rule-based. Bot-like detection is only a heuristic and may produce false positives. Results must not be interpreted as real cryptocurrency market findings or investment advice.
