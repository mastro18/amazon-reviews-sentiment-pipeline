# Amazon Reviews Analytics and Sentiment Pipeline

## Overview
This project analyzes product review and metadata from the Amazon Reviews 2023 dataset using a reproducible notebook workflow. It focuses on:

- dataset extraction and CSV preparation from streaming Hugging Face sources
- category-level rating and review analysis
- product feature frequency mining
- trend visualization over time
- sentiment feature engineering by combining text sentiment and normalized ratings

## Dataset Source
The notebook uses the Hugging Face dataset:

- `McAuley-Lab/Amazon-Reviews-2023`

Processed categories:

- CDs and Vinyl
- Video Games
- Automotive
- Books
- Gift Cards

For each category, both review and metadata streams are used.

## Workflow Summary

### 1. Dataset Preparation
- Streams review and metadata records from Hugging Face.
- Writes a fixed sample (default: 5000 rows per file) to local CSV files.
- Produces paired files per category:
  - `review_<category>.csv`
  - `meta_<category>.csv`

### 2. Rating and Review Analysis
- Computes mean `average_rating` by category.
- Visualizes category averages with bar charts.
- Selects top products by review volume (`rating_number`).
- Extracts and counts frequent product feature phrases.
- Detects products with many reviews but relatively lower scores.
- Builds word clouds and top-word summaries from selected review text.
- Plots monthly rating trends by converting timestamps to year-month periods.

### 3. Sentiment Feature Engineering
- Uses VADER sentiment (`nltk.sentiment.vader`) for review text.
- Normalizes star ratings to `[0, 1]`.
- Computes a composite score:

`final_sentiment_score = 0.6 * text_sentiment + 0.4 * normalized_rating`

- Visualizes score distributions per category with histograms.


## How To Run
1. Open [amazon_reviews_sentiment_pipeline.ipynb](amazon_reviews_sentiment_pipeline.ipynb) in Jupyter or VS Code Notebook.
2. Run cells from top to bottom.
3. Wait for CSV export and visual output generation.
4. Review printed summaries and plots for each category.

## Generated Outputs
Typical outputs include:

- local CSV snapshots for review/meta data by category
- average-rating bar chart
- top-review-count product summaries
- frequent-feature text summaries
- review word clouds for selected low-rated/high-volume products
- monthly rating trend plots
- final sentiment score histograms

## Notes and Limitations
- Data loading uses streaming plus fixed-size sampling, so analyses are sample-based and may vary across runs.
- Results depend on selected categories and thresholds (for example, low-rated/high-volume filter rules).
- Sentiment is lexicon-based (VADER) and may not capture all domain-specific context.

## Contributors

https://github.com/sdi2200200
