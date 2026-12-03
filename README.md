# Twitter Scraping and Lexicon Sentiment Analysis for Indonesian Product Discussions

A research pipeline that collects Indonesian-language tweets about consumer products and services, cleans them with Indonesian-specific preprocessing, and scores sentiment with a weighted Indonesian sentiment lexicon. It is currently applied to telecom and home-internet providers (e.g. IndiHome, Telkomsel, IM3/Indosat, XL/Axis, Biznet, First Media, MyRepublic, Iconnet, Starlink), but the product keywords are configurable.

## Pipeline

| Step | Notebook | What it does |
|------|----------|--------------|
| 1. Collect | [`Twitter_Crawl.ipynb`](Twitter_Crawl.ipynb) | Logs in to X with Selenium, searches a product keyword on the *Latest* tab, auto-scrolls, and saves tweets to a semicolon-delimited CSV |
| 2. Preprocess and score | [`Data Preprocessing.ipynb`](Data%20Preprocessing.ipynb) | Merges crawl files, cleans text, removes product keywords, and computes a lexicon-based sentiment score per tweet |
| 3. Analyse | [`Tweet Analysis.ipynb`](Tweet%20Analysis.ipynb) | Sentiment distribution, descriptive statistics, word frequencies, word clouds and word correlations |

## Method

**Collection**
- Tweets are collected by browser automation (Selenium + Chrome), not the X API.
- For each tweet the crawler extracts the display name, handle, timestamp, text, emojis, and reply/repost/like counts.
- Filters drop tweets from the product's own accounts, ads, and tweets that only tag an official account. A tweet must also contain the target keyword.
- Duplicates are skipped during the crawl and again at preprocessing.

**Preprocessing**
- Timestamps are converted from UTC to Asia/Jakarta.
- Text is cleaned with `tweet-preprocessor` (URLs, mentions, hashtags), lowercased, and stripped of emojis, emoticons, digits, punctuation and non-ASCII characters.
- Slang words are normalised and stopwords are removed, using Indonesian resources adapted from [louisowen6/NLP_bahasa_resources](https://github.com/louisowen6/NLP_bahasa_resources) (`Indonesia_Sentiment_Analysis/cleaning_source/`).
- Product and brand keywords are removed from the cleaned text so brand names do not influence scoring or word counts.
- Tweets that are empty after cleaning are dropped.

**Sentiment scoring**
- Each tweet's score is the sum of the lexicon weights of the words it contains (`Indonesia_Sentiment_Analysis/lexicon/full_lexicon_afa.csv`).
- If a negation word (`bukan`, `tidak`, `ga`, `gk`, `kgk`, `gak`, `tdk`, `bkn`) comes directly before a lexicon word, that word's weight is flipped.
- A score below 0 is counted as **negative**. A score of 0 or above is counted as **non-negative**, which groups neutral and positive tweets together.

**Analysis**
- Share of negative vs. non-negative tweets per product.
- Sentiment distribution (KDE plot, boxplot) with mean, quartiles, mode, range and IQR-based outliers.
- Most frequent words and word clouds.
- Frequent words that are not in the lexicon (after Sastrawi stemming), as candidates for lexicon expansion.
- Top absolute pairwise correlations between lexicon words, exported to `Complete_Analysis.csv`.

## Example result

IndiHome sample of 550 tweets: 406 negative (73.8%) and 144 non-negative (26.2%).

## Repository structure

```
.
├── Twitter_Crawl.ipynb
├── Data Preprocessing.ipynb
├── Tweet Analysis.ipynb
├── requirements.txt
└── Indonesia_Sentiment_Analysis/
    ├── lexicon/            # weighted Indonesian sentiment lexicon
    └── cleaning_source/    # stopword and slang dictionaries
```

## Getting started

**Requirements:** Python 3, Google Chrome with a matching ChromeDriver, and an X account for the crawler.

```bash
git clone https://github.com/Citrayaf/Twitter-Scrap-and-Sentiment-Analysis.git
cd Twitter-Scrap-and-Sentiment-Analysis
pip install -r requirements.txt
python -c "import nltk; nltk.download('punkt')"
```

**Running the pipeline for a new product**

1. In `Twitter_Crawl.ipynb`, set your X login, the search keyword, and the account, username and tweet-text filters. Keep credentials out of version control.
2. Run the crawl and save the CSV. Repeat for each crawl session.
3. In `Data Preprocessing.ipynb`, list your crawl files, set the product keywords to remove, and set the output filename.
4. In `Tweet Analysis.ipynb`, point to the preprocessed file and run the analysis.

## Limitations

- Lexicon scoring ignores context, sarcasm and mixed sentiment, and covers only words present in the lexicon.
- Negation is detected only from the immediately preceding word.
- There are no manually labelled ground-truth data yet, so no accuracy or F1 is reported.
- Tweets come from keyword search results and are not a random sample of users.
- Automated collection from X may conflict with its terms of service. Use this project for research only, and avoid publishing raw tweets or handles.

## Contributing

Issues and pull requests are welcome.
