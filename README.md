# Sentiment Analysis Project with Flask

A Flask web application that classifies restaurant reviews as positive or negative using trained machine-learning models.

## Overview

This project implements a sentiment analysis web application using Flask. It analyses restaurant reviews and classifies them as positive or negative, comparing two trained classifiers — a Support Vector Classifier (SVC) and Multinomial Naive Bayes — in an NLP pipeline that uses CountVectorizer for text feature extraction.

## Features

- **Web application:** Enter a restaurant review and get a real-time sentiment result.
- **Machine learning:** Trained SVC and Multinomial Naive Bayes pipeline models, saved in the repository as `svc_pipeline_model.pkl` and `MultiNB_pipeline_model.pkl`.
- **Text processing:** CountVectorizer-based feature extraction for review text.
- **Visualisation:** Matplotlib used for visualising data insights.
- **Report:** A project report is included as `mpl_report senti-1.pdf`.

## Tech Stack

- **Language:** Python 3
- **Web framework:** Flask
- **ML / NLP:** scikit-learn (SVC, MultinomialNB, CountVectorizer), Pandas, NumPy
- **Visualisation:** Matplotlib

## Getting Started

Ensure you have Python 3 installed, then:

```sh
git clone https://github.com/sumeetpatil01/Sentimentanalysis.git
cd Sentimentanalysis
pip install -r requirements.txt
python app.py
```

Then navigate to <http://localhost:5000/> in your web browser.

## Project Structure

```text
Sentimentanalysis/
├── app.py                        # Main Flask application
├── main.py                       # Additional Python entry point
├── Template/                     # HTML templates for the web interface
├── requirements.txt              # Python dependencies
├── svc_pipeline_model.pkl        # Trained SVC pipeline model
├── MultiNB_pipeline_model.pkl    # Trained Multinomial Naive Bayes pipeline model
├── mpl_report senti-1.pdf        # Project report
└── README.md
```

## Author

**Sumeet Patil** — Forward Deployed Engineer, Bengaluru

- Portfolio: <https://main--sumeetpatil-portfolio.netlify.app>
- GitHub: <https://github.com/sumeetpatil01>
- LinkedIn: <https://www.linkedin.com/in/sumeet-patil-2b70bb227>
- LeetCode: <https://leetcode.com/u/sumeetpatil01/>
