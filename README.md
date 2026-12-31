# NLP projects

Three natural language processing projects in Python.

| Notebook | What it does | Methods |
|---|---|---|
| `fake_news_classifier.ipynb` | Labels news articles FAKE or REAL | Bag of words, Naive Bayes |
| `authorship_attribution.ipynb` | Shakespeare or Austen? | Bigram model, Laplace smoothing |
| `codepal_chatbot.ipynb` | Helps students with coding problems | Regular expressions |

## Fake news results
6,335 articles, 70/30 stratified split, **82.8% accuracy** on 1,901 test articles.

| Class | Precision | Recall | F1 |
|---|---|---|---|
| FAKE | 0.78 | 0.90 | 0.84 |
| REAL | 0.89 | 0.75 | 0.81 |

**Limitation:** some of the strongest features (such as "oct") reflect when and where articles were collected, not whether they are true.

## Run it
Open a notebook in Google Colab, or:

    pip install -r requirements.txt
    jupyter notebook
