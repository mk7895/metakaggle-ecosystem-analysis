# Exploring the Kaggle Data Ecosystem with Python

This project analyses more than 325,000 Kaggle datasets and 5,600 competitions
to examine dataset engagement, competition activity, textual characteristics
and the structure of Kaggle’s tag taxonomy. It combines API and web data
collection, pandas-based data engineering, text analysis, exploratory modelling
and network visualisation.

## Analysis workflow

- `DataScraping-index.ipynb` — Kaggle API discovery, Selenium collection,
  BeautifulSoup parsing, checkpointed CSV output and exploratory analysis
- `MetaKaggle–Analysis.ipynb` — pandas data engineering, tag hierarchy work,
  NLP preprocessing, TF-IDF, regression/classification experiments and graph
  visualisation
- `MetaKaggle-CompetitionAnalysis.ipynb` — longitudinal competition,
  participant and reward analysis
- `MetaKaggle-Final.ipynb` — tag-frequency, engagement and taxonomy
  visualisations using pandas, Matplotlib, NumPy and PyGraphviz

## Data

The notebooks use Kaggle’s public Meta Kaggle dataset. Raw and intermediate
files are omitted because of their size; reproducing the analysis requires
downloading the source data and configuring Kaggle credentials locally.

## Main Python libraries

`pandas`, `numpy`, `matplotlib`, `scikit-learn`, `nltk`, `kaggle`,
`selenium`, `beautifulsoup4`, `graphviz`, `pygraphviz`, `ipywidgets`
