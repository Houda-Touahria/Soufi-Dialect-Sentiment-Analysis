# Soufi Algerian Dialect Sentiment Analysis

A Lexicon-Based Sentiment Analysis Model for the Soufi Algerian Arabic Dialect 🇩🇿

## Overview

This project aims to develop a **Lexicon-Based Sentiment Analysis Model** for analyzing text written in the Soufi Algerian Arabic dialect.

The model uses a dedicated sentiment lexicon containing positive, negative, and neutral words and expressions. Each entry is associated with a sentiment polarity and a numerical score, which is used to estimate the overall sentiment of a sentence.

The project addresses the challenges of Natural Language Processing (NLP) for low-resource dialects, particularly the lack of linguistic resources and the diversity of dialectal expressions.

## Objectives

- Develop a dedicated sentiment lexicon for the Soufi Algerian dialect.
- Analyze sentiment in dialectal Arabic sentences.
- Apply Arabic text normalization to handle writing variations.
- Use lexical matching and sentiment scoring to determine sentence polarity.
- Provide explainable predictions based on matched words and their scores.
- Evaluate the model and identify its limitations.

## Dataset and Lexicon

The project uses two main resources:

### 1. Soufi Sentiment Lexicon

The custom lexicon contains three sentiment categories:

- **Positive:** Words and expressions expressing positive sentiment.
- **Negative:** Words and expressions expressing negative sentiment.
- **Neutral:** Words and expressions without an explicitly positive or negative polarity.

Each lexicon entry includes:
- `word`: The word or expression.
- `polarity`: Its sentiment category.
- `score`: Its associated numerical sentiment score.

The lexicon contains approximately **2,220 entries**.

### 2. Test Corpus

The evaluation corpus contains **2,764 unique sentences** after data cleaning and preprocessing.

| Sentiment | Number of sentences |
|---|---:|
| Positive | 1,532 |
| Negative | 1,232 |
| **Total** | **2,764** |

The test corpus currently contains positive and negative ground-truth labels.

## Methodology

The model follows a lexicon-based sentiment analysis pipeline.

### 1. Text Preprocessing and Normalization

Arabic text normalization is applied to reduce writing variations and improve lexical matching.

### 2. Lexicon Preparation

The sentiment lexicon is loaded, validated, and prepared for matching.

### 3. Lexical Matching

The model searches for words and expressions from the sentiment lexicon in each input sentence.

The matching process includes:
- Exact Matching.
- Controlled Fuzzy Matching.
- Prioritizing longer expressions to avoid incorrect overlapping matches.

### 4. Sentiment Scoring

The sentiment scores of matched lexical entries are combined to calculate the sentence-level sentiment score.

### 5. Sentiment Classification

Based on the available lexical evidence, the model produces one of the following outcomes:

- Positive
- Negative
- Neutral
- Unresolved

`Unresolved` indicates that the available lexical evidence is insufficient to assign a reliable sentiment category.

### 6. Model Evaluation

The model is evaluated using:

- Precision
- Recall
- F1-score
- Macro F1-score
- Coverage
- Confusion Matrix

## Technologies

- R
- Google Colab
- Natural Language Processing (NLP)
- Lexicon-Based Sentiment Analysis
- Arabic Text Processing
- `readxl`
- `stringi`
- `stringdist`

## Evaluation Results

The current evaluation produced the following results:

| Metric | Result |
|---|---:|
| Conditional Accuracy | 79.27% |
| Coverage | 51.3% |
| Positive Precision | 0.782 |
| Positive Recall | 0.984 |
| Positive F1-score | 0.871 |
| Negative Precision | 0.890 |
| Negative Recall | 0.317 |
| Negative F1-score | 0.467 |
| Macro F1-score | 0.669 |

**Important:** Conditional accuracy is calculated only on sentences receiving resolved positive or negative predictions. It is not the overall accuracy across all test sentences.

### Prediction Distribution

| Prediction | Number of sentences |
|---|---:|
| Positive | 1,273 |
| Negative | 145 |
| Neutral | 223 |
| Unresolved | 1,123 |
| **Total** | **2,764** |

These results show that the model currently identifies positive sentiment more effectively than negative sentiment. The low negative recall and limited coverage indicate areas that require further improvement.

## Limitations and Challenges

The performance of the proposed model is influenced by the linguistic complexity and diversity of the Soufi Algerian dialect.

The current sentiment lexicon does not cover all dialectal words, expressions, spelling variations, and contextual meanings. Consequently, some sentences cannot be classified because their relevant words are not represented in the lexicon.

Other challenges include:

- Dialectal spelling variations.
- Unrecognized local expressions.
- Context-dependent sentiment.
- Sarcasm and irony.
- Negation and phrase-level meaning.
- Difficulty distinguishing sentiment-bearing words from neutral vocabulary.

The evaluation also reveals an imbalance in sentiment detection, particularly a lower recall for negative sentiment compared with positive sentiment.

These findings motivate continuous lexicon expansion, improved dialect normalization, and more effective handling of multi-word expressions and contextual sentiment.

## Future Improvements

Planned improvements include:

- Expanding the Soufi sentiment lexicon.
- Adding frequently used dialectal expressions.
- Improving Arabic dialect normalization.
- Reviewing unmatched and misclassified sentences.
- Improving negative sentiment detection.
- Handling negation and multi-word expressions.
- Increasing evaluation coverage.
- Extending the test corpus with additional validated annotations.

## Project Structure

The repository is intended to contain the following files:

```text
Soufi-Sentiment-Analysis/
│
├── README.md
│
├── notebooks/
│   └── Soufi_Lexicon_Model_Improved_GitHub.ipynb
│
├── data/
│   ├── Soufi_Lexicon_With_Score_And_Neutral.xlsx
│   └── Soufi_Test_Corpus_Final_Ready.xlsx

```

*Note: Update the repository structure to match the files you actually upload.*

## How to Run

1. Open the notebook using Google Colab.
2. Upload the sentiment lexicon and test corpus files.
3. Run the notebook cells in order.
4. Test the model using Soufi dialect sentences.
5. Evaluate the predictions using the provided evaluation section.

## Research Contribution

This project contributes to the exploration of lexicon-based sentiment analysis for an underrepresented Algerian Arabic dialect.

By developing a dedicated sentiment lexicon and an explainable scoring approach, the project represents an initial step toward building linguistic resources for Soufi dialect NLP.

## Author

Developed as an NLP project focused on sentiment analysis in the Soufi Algerian Arabic dialect.

## Keywords

`Soufi Dialect` · `Algerian Arabic` · `Sentiment Analysis` · `Lexicon-Based Approach` · `Arabic NLP` · `Natural Language Processing` · `R Programming` · `Low-Resource Languages`

---

**Project Status:** Ongoing Development 🚀
