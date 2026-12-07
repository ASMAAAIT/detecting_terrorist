# Detecting Potentially Harmful Content on Social Media

## Project Overview

This project explores text analysis techniques for identifying potentially harmful or suspicious language in social media comments. It uses Natural Language Processing (NLP), sentiment analysis, keyword-based rules, fuzzy matching, and experiments with distributed processing and a pre-trained transformer model.

The goal is to explore how text-processing methods can support the analysis and moderation of online content. This is an educational prototype, not an operational terrorist-content detection system.

## Objectives

- Load and explore social media comment data.
- Clean and normalize text before analysis.
- Perform sentiment analysis using VADER.
- Identify comments containing selected potentially suspicious keywords.
- Explore fuzzy string matching to handle approximate word matches.
- Visualize sentiment and keyword-flagging results.
- Experiment with PySpark, Dask, and a pre-trained Transformers pipeline.

## Dataset

The notebook reads a file named `comment.csv`. The inspected dataset contains **3,501 records** and the following columns:

| Column | Description |
|---|---|
| `Post_Title` | Title of the original post |
| `Post_Author` | Author of the post |
| `Post_URL` | URL of the original post |
| `Comment_Author` | Author of the comment |
| `Comment_Body` | Text of the comment |
| `Comment_Score` | Score associated with the comment |

The `Comment_Author` column contains missing values in the inspected data. The notebook reads the CSV using `latin-1` encoding.

**Dataset note:** The notebook expects `comment.csv` to be available in the runtime. Make sure you have the right to redistribute the dataset before uploading it to a public repository. Do not publish personal or sensitive information unnecessarily.

## Workflow and Methods

### 1. Data loading and exploration

The project uses Pandas to load the CSV file and inspect its structure, data types, missing values, and sample records. The `chardet` package is also explored to identify the file encoding.

### 2. Text preprocessing

The notebook creates a `Cleaned_Comment` column by applying several text-cleaning steps:

- Removing punctuation and special characters.
- Converting text to lowercase.
- Removing numbers.
- Tokenizing text with NLTK.
- Removing English stopwords.
- Applying Porter stemming.

### 3. Sentiment analysis with VADER

VADER is used to assign one of three sentiment labels:

- **Positive**
- **Negative**
- **Neutral**

The classification is based on VADER's compound sentiment score. This step measures sentiment; it does **not** determine whether a comment contains extremist or terrorist content.

### 4. Keyword-based flagging

A rule-based method checks cleaned comments for a predefined list of potentially suspicious terms. It creates a binary `Suspicious` indicator:

- `1`: at least one selected keyword was found.
- `0`: none of the selected keywords was found.

This is a simple exploratory baseline. A keyword match is not proof of harmful intent or illegal activity.

### 5. Fuzzy matching

The notebook also explores FuzzyWuzzy to identify approximate matches between words in comments and selected keywords. This creates a `Suspicious_Fuzzy` indicator.

Fuzzy matching can help detect spelling variations, but it can also increase false positives and requires careful evaluation.

### 6. Data visualization

Matplotlib and WordCloud are used to explore the results, including:

- Sentiment distribution.
- Counts and proportions of comments flagged by keyword rules.
- Frequently occurring words in comments flagged by fuzzy matching.

### 7. Experiments with scalable processing and Transformers

The notebook includes exploratory implementations using:

- **PySpark** for DataFrame-based processing.
- **Dask** for partition-based processing.
- **Hugging Face Transformers** through a pre-trained sentiment-analysis pipeline.

The Transformers pipeline in the notebook uses a general sentiment model. It is not a model fine-tuned to detect terrorist or extremist content. These experiments should therefore be interpreted as technical exploration, not validated harmful-content classification.

## Technologies Used

- Python
- Pandas
- Regular Expressions (`re`)
- NLTK
- VADER Sentiment
- FuzzyWuzzy
- Matplotlib
- WordCloud
- PySpark
- Dask
- Hugging Face Transformers

## Getting Started

### Requirements

Python 3.9 or later is recommended. Some distributed-processing components may require additional Java or environment configuration.

### Installation

Install the libraries used in the notebook:

```bash
pip install pandas chardet nltk vaderSentiment fuzzywuzzy[speedup] matplotlib wordcloud
pip install pyspark dask distributed transformers
```

### Run the notebook

1. Clone or download this repository.
2. Place the authorized dataset file named `comment.csv` in the notebook's working directory.
3. Open `detecting_terrorist_on_social_media.ipynb` in Jupyter Notebook or Google Colab.
4. Run the cells in order, checking that the required packages and NLTK resources are available.

The notebook contains Google Colab-style installation commands in some cells. If you run it locally, adapt those commands to your environment (for example, use `%pip install package` in a notebook).

## Current Limitations

This project is an ongoing learning project. Its current approach has important limitations:

- Keyword matching relies on a manually selected vocabulary and may miss context.
- A word can appear in an educational, news, critical, or unrelated discussion without indicating harmful intent.
- Fuzzy matching may produce false positives.
- VADER and the pre-trained sentiment pipeline classify sentiment, not terrorist content.
- The current notebook does not establish validated classification performance using ground-truth labels, a held-out test set, and metrics such as precision, recall, and F1-score.
- Results depend on the dataset, language, preprocessing choices, and model assumptions.

For these reasons, flags should be treated only as exploratory signals and should never be used alone to make decisions about individuals or to automatically remove content.

## Planned Improvements

Possible next steps include:

1. Verify dataset provenance, permissions, quality, and label availability.
2. Add a clearly defined and responsibly sourced set of ground-truth labels, if available.
3. Build a baseline text-classification pipeline using TF-IDF and Logistic Regression.
4. Split labeled data into training, validation, and test sets without data leakage.
5. Evaluate with precision, recall, F1-score, and a confusion matrix.
6. Examine false positives and false negatives, including the effect of context and language.
7. Compare a suitable fine-tuned text-classification model with the baseline, if sufficient labeled data and computational resources are available.
8. Document limitations, potential bias, and appropriate human review.

## Repository Contents

```text
.
├── detecting_terrorist_on_social_media.ipynb
├── comment.csv                 # Dataset, if redistribution is permitted
└── README.md
```

The dataset file may not be included in this repository. If it is not present, obtain it separately from its authorized source and place it in the notebook's working directory.

## Disclaimer

This repository is for educational and research purposes. It explores NLP and text-analysis methods. It does not provide a reliable or validated system for identifying terrorist activity, determining a person's intent, or making enforcement decisions. Automated text flags can be wrong and require context and careful human assessment.

## Author

**Asmaa Ait El Haj**

GitHub: [ASMAAAIT](https://github.com/ASMAAAIT)
