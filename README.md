# Christmas Sentiment Analysis

A set of Jupyter notebooks and supporting files for collecting and exploring Christmas-themed article text. Notebooks scrape articles, store transcripts, and build a document-term matrix. The repository also includes a word-cloud image and a PowerPoint write-up.

## Features

- Scrape Christmas-related articles into per-author transcript files (`Analysis/Sample.ipynb` and `Analysis/Scrape.ipynb`)
- Saved transcripts under `Analysis/transcripts/`
- Document-term matrix notebook and pickle (`Analysis/DTM.ipynb`, `Analysis/dtm.pkl`)
- Word-cloud image (`WordCloud.png`) and related image files
- PowerPoint presentation (`Christmas Sentiment Analysis.pptx`)

Source sites used in `Sample.ipynb` may have changed since the notebooks were written; scrapers that target specific CSS classes can fail if a page layout has changed.

## Tech stack

- Python 3 (notebook metadata uses 3.8.3)
- Jupyter Notebook
- `requests`, Beautiful Soup, pandas, and `lxml` (from `Sample.ipynb`)
- pickle for transcript files

## Getting started

```bash
python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install jupyter requests beautifulsoup4 lxml pandas
jupyter notebook
```

Open the notebooks under `Analysis/`. Start with `Sample.ipynb` to see the scrape-and-transcript flow, then `DTM.ipynb` for the document-term matrix.

## Project structure

```text
Analysis/
  Sample.ipynb
  Scrape.ipynb
  DTM.ipynb
  transcripts/          # pickled article text by author
  dtm.pkl
  stringData.txt
Christmas Sentiment Analysis.pptx
WordCloud.png
```

## Author

Jerwin A. Carreon (https://github.com/jer-hub)
