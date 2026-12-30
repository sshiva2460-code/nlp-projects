# SMS Spam Detection using NLP

## Project Overview
This project focuses on classifying SMS messages as **Spam** or **Ham (Legitimate)** using Natural Language Processing (NLP) and Machine Learning.

The objective is to preprocess text messages, convert them into numerical features using different text vectorization techniques, and compare their classification performance.

## Dataset
- **Dataset:** SMS Spam Collection
- **Total messages after removing duplicates:** 5,169
- **Ham messages:** 4,516
- **Spam messages:** 653

The dataset contains SMS messages labelled as either ham or spam.

## Technologies & Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- NLTK
- Scikit-learn
- Jupyter Notebook

## Project Workflow

1. **Data Understanding and Cleaning**
   - Loaded and explored the dataset.
   - Checked missing values and duplicate records.
   - Removed duplicate messages.

2. **Exploratory Data Analysis (EDA)**
   - Analysed the distribution of ham and spam messages.
   - Compared message lengths.
   - Visualized the data using charts.

3. **Text Preprocessing**
   - Lowercasing
   - Punctuation removal
   - Tokenization
   - Stop-word removal
   - Stemming
   - Lemmatization

4. **Text Vectorization**
   - Bag of Words (BoW)
   - Term Frequency–Inverse Document Frequency (TF-IDF)

5. **Model Training**
   - Multinomial Naive Bayes classifier

6. **Model Evaluation**
   - Accuracy
   - Precision
   - Recall
   - F1-score
   - Confusion Matrix

## Model Comparison

Both vectorization techniques were evaluated using the same Multinomial Naive Bayes classifier and train-test split.

| Metric | TF-IDF | Bag of Words |
|---|---:|---:|
| Accuracy | 97% | 97.68% |
| Spam Precision | 1.00 | 0.93 |
| Spam Recall | 0.73 | 0.89 |
| Spam F1-score | 0.84 | 0.91 |
| Ham Recall | 1.00 | 0.99 |

## Conclusion

The results show that the choice of vectorization technique depends on the intended use case.

- **Bag of Words:** More suitable when the priority is to identify a larger proportion of spam messages. It achieved a spam recall of 89%, detecting 116 out of 131 spam messages.
- **TF-IDF:** More suitable when the priority is to correctly identify legitimate messages. It achieved 100% ham recall, correctly identifying all 903 ham messages in the test set.

Based on this experiment, Bag of Words performed better in overall accuracy and spam detection, while TF-IDF performed better in avoiding false spam classifications.

*Note: These results are based on the particular train-test split used in this project. Performance may vary on unseen data.*

## Project Structure

```text
SMS-Spam-Detection/
│
├── notebooks/
│   └── 01_data_understanding.ipynb
│
├── README.md
└── requirements.txt
```

## How to Run

1. Clone this repository.
2. Install the required libraries:

   ```bash
   pip install -r requirements.txt
   ```

3. Download the SMS Spam Collection dataset and place it in the appropriate location.
4. Open the notebook using Jupyter Notebook.
5. Run the cells sequentially.

## Dataset Source

[UCI Machine Learning Repository – SMS Spam Collection](https://archive.ics.uci.edu/dataset/228/sms+spam+collection)

---

**Project Type:** Natural Language Processing | Machine Learning

**Status:** Completed
