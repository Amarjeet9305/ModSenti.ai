# Mood-Based Learning Recommender

A simple Flask + NLP app: type how you're feeling, and it recommends learning
activities suited to your current mood.

## How it works
- Uses **TextBlob** to compute sentiment polarity/subjectivity from your text.
- Combines this with simple keyword checks (e.g. "stressed", "sad", "tired")
  to classify your mood into: **Happy**, **Calm**, **Sad**, or **Stressed**.
- Looks up a matching set of study tips + recommended activities.

## Setup

```bash
pip install -r requirements.txt
python app.py
```

Then open **http://127.0.0.1:5000** in your browser.

## Project structure
```
mood_learning/
├── app.py              # Flask app + sentiment/mood logic
├── requirements.txt
├── templates/
│   └── index.html       # Form + results page
└── static/
    └── style.css
```

## Extending this project
- Swap TextBlob for VADER or a HuggingFace transformer model for more nuanced sentiment.
- Add a database to log mood history over time and chart trends.
- Connect real course/video APIs (YouTube, Khan Academy) instead of static text lists.
- Add user login so recommendations personalize per student.
