# Natural Language Processing: App Review Analysis

Notebooks that mine mobile app reviews for sentiment and recurring complaint themes.

## Files
| Notebook | What it does |
|---|---|
| `Sentiment Analysis App reviews.ipynb` | Cleans reviews of health and fitness apps, draws word clouds, and scores sentiment with VADER and TextBlob |
| `Topic Modelling -TextData_K-Means_Doc2Vec_LDA.ipynb` | Takes reviews rated 3 stars or lower, embeds them with Doc2Vec, clusters them with K-Means (k=5) and runs LDA topic modelling |

## Data (not included)
- Sentiment: `reviews.csv` with `App_Name` and `Review` columns, plus `stopwords.txt`.
- Topics: CSV files in `../Data/App_Store_Reviews/` with `author, title, review, stars, iso, version, date, product_id, vendor_id, store`, plus `../Data/stopwords_sk.txt`.

## Setup
Legacy code: use an environment with **gensim 3.x** and **pandas below 1.0**.
```bash
pip install "gensim<4" "pandas<1.0" nltk textblob wordcloud matplotlib scikit-learn emoji jupyter
python -m nltk.downloader vader_lexicon wordnet
```

## Usage
Run `jupyter notebook`, change the hard-coded Windows paths near the top of each notebook, then run the cells in order.
