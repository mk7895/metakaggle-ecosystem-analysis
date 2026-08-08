# Exploring the Kaggle Data Ecosystem with Python

A Human-Centered Data Science course project using Kaggle and Meta Kaggle data
to study dataset popularity, competition activity, dataset descriptions, and the
platform's tag taxonomy.

The selected notebooks demonstrate breadth in Python data work. They are
preserved unchanged from the original project, including historical execution
outputs, and are not presented as a production data pipeline.

## Selected notebooks

- `DataScraping-index.ipynb` — Kaggle API discovery, Selenium collection,
  BeautifulSoup parsing, checkpointed CSV output, and exploratory analysis
- `MetaKaggle–Analysis.ipynb` — pandas data engineering, tag hierarchy work,
  NLP preprocessing, TF-IDF, regression/classification experiments, and graph
  visualisation
- `MetaKaggle-CompetitionAnalysis.ipynb` — longitudinal competition, participant,
  and reward analysis
- `MetaKaggle-Final.ipynb` — selected tag-frequency, engagement, and taxonomy
  visualisations using pandas, Matplotlib, NumPy, and PyGraphviz

Earlier or overlapping exploratory notebooks are deliberately omitted so the
repository does not look like an uncurated assignment dump.

## Data policy

No CSV, scraped page source, transformed dataset, HTML export, PDF, or standalone
figure is included. Several local data files are 150–938 MB, and the folder as a
whole contains multiple gigabytes of logical source/intermediate data.

The analysis uses Kaggle's public Meta Kaggle dataset, which Kaggle currently
publishes under the Apache 2.0 licence:
<https://www.kaggle.com/datasets/kaggle/meta-kaggle>.

The scraping notebook expects Kaggle authentication to be configured locally.
No API token or `kaggle.json` file is included or required in the repository
history. Local credentials must never be committed.

## Main Python libraries

`pandas`, `numpy`, `matplotlib`, `scikit-learn`, `nltk`, `kaggle`, `selenium`,
`beautifulsoup4`, `graphviz`, `pygraphviz`, `ipywidgets`

## Limitations of the archived notebooks

- Selenium selectors and the local ChromeDriver path reflect the original
  environment and may no longer match Kaggle's current site.
- One historical output in the scraping notebook records a `TypeError` from an
  exploratory cell; the source is retained unchanged to preserve the original
  submission.
- Notebook kernel metadata is stale, and the notebooks rely on local input files
  that are intentionally not redistributed.
- The analyses are exploratory and should not be described as causal or
  production-grade machine-learning work.
