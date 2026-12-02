# Twitter Sentiment Analysis

## Oasis Infobyte Data Analytics Internship
**Level 3 – Task 4: Sentiment Analysis**

### Project Overview
This project uses Natural Language Processing (NLP) and Machine Learning techniques to classify Twitter posts into three sentiment categories: Positive, Negative and Neutral.

### Dataset
- **Source:** Kaggle – Twitter Entity Sentiment Analysis
- Training file: `twitter_training.csv`
- Validation file: `twitter_validation.csv`
- The training dataset initially contained 74,682 records.
- Irrelevant sentiment records were excluded from the three-class classification task.

### Technologies Used
- Python
- Google Colab
- Pandas and NumPy
- Matplotlib and Seaborn
- NLTK
- Scikit-learn
- WordCloud

### Project Workflow

1. Dataset loading and exploration
2. Missing-value and duplicate handling
3. Text preprocessing:
   - Lowercase conversion
   - URL and punctuation removal
   - Stopword removal
   - Tokenisation
4. Sentiment distribution visualisation
5. TF-IDF feature extraction
6. 80:20 train-test split
7. Model training:
   - Multinomial Naive Bayes
   - Logistic Regression
8. Model evaluation using accuracy, precision, recall and F1-score
9. Confusion matrix visualisation
10. WordCloud generation
11. Error analysis

### Visualisations
- Sentiment distribution bar chart
- Confusion matrices for both models
- Positive, Negative and Neutral WordClouds

### Error Analysis
The Logistic Regression model produced 3,004 misclassified tweets in the test dataset. The examples highlighted challenges involving short messages, context, informal language and complex expressions.

### Real-World Applications
- Customer feedback analysis
- Brand reputation monitoring
- Social media opinion analysis
- Customer satisfaction monitoring

### Project Files
- `Sentiment_Analysis.ipynb` – Complete Google Colab notebook.
- ### Data Cleaning and Filtering

- The original training dataset contained 74,682 records across four sentiment categories.
- Missing tweet records were removed during data cleaning.
- The `Irrelevant` sentiment category was excluded because this project focuses on three-class sentiment classification: Positive, Negative and Neutral.
- After cleaning and filtering, 58,448 training records were used for model development.
- The validation dataset contains 1,000 records, including 172 records labelled Irrelevant.

### Final Training Dataset Distribution

| Sentiment | Records |
|---|---:|
| Negative | 21,542 |
| Positive | 19,530 |
| Neutral | 17,376 |
| **Total** | **58,448** |

### Conclusion
This project demonstrates how NLP and machine learning can be applied to social media sentiment classification. It also compares two classification algorithms and examines their prediction errors.

### Internship
Oasis Infobyte – Data Analytics Internship
