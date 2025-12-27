# NLP Classifier Project

This repository contains two main NLP projects focused on text classification and analysis.

## Projects

### 1. Fake News Classifier
A comprehensive fake news detection system using machine learning and NLP techniques.

**Features:**
- Text preprocessing and cleaning
- Sentiment analysis using TextBlob
- TF-IDF feature extraction
- Logistic Regression classification
- Topic modeling with LDA
- Word cloud visualization
- Sentiment distribution analysis

**Performance:**
- Accuracy: 95%
- Precision: 0.96 (Fake), 0.94 (Real)
- Recall: 0.94 (Fake), 0.96 (Real)

**Key Insights:**
- Fake news articles tend to be more negative in tone
- Real news articles are generally neutral in sentiment
- Positive sentiment is rare in both, but slightly more common in real news

### 2. Disease Symptom Prediction
A system for predicting diseases based on symptoms using NLP and machine learning.

## Installation

1. Clone the repository:
```bash
git clone https://github.com/preptij/nlp_classifier.git
cd nlp_classifier
```

2. Install the required dependencies:
```bash
pip install -r requirements.txt
```

## Dependencies

- pandas
- numpy
- scikit-learn
- matplotlib
- seaborn
- nltk
- wordcloud
- textblob

## Usage

### Fake News Classifier
1. Open the `Fake-news classifier/Fake-news classifier1.ipynb` notebook
2. Run the cells sequentially to:
   - Install dependencies
   - Load and preprocess the dataset
   - Train the classification model
   - Generate visualizations and insights

### Disease Symptom Prediction
Navigate to the `disease_symptom_prediction/` directory and follow the instructions there.

## Dataset

The fake news classifier uses the WELFake dataset, which contains articles labeled as fake (0) or real (1).

## Visualizations

The project includes several visualizations:
- Word clouds for fake news
- Sentiment distribution plots
- Topic modeling results
- Fake vs Real news comparison charts

## Contributing

Feel free to submit pull requests or open issues for improvements and bug fixes.

## License

This project is open source and available under the MIT License.
