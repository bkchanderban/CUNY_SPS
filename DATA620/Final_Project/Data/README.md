# Data Sources

The datasets employed within this project were obtained from the University of California, San Diego (UCSD) Goodreads Book Graph, specifically the **Fantasy and Paranormal** genre subset.

**Data Source:** [UCSD Goodreads Datasets](https://cseweb.ucsd.edu/~jmcauley/datasets/goodreads.html)

## Required Datasets

- `goodreads_books_fantasy_paranormal.json.gz` — Contains metadata pertaining to books within the Fantasy and Paranormal subset.
- `goodreads_reviews_fantasy_paranormal.json.gz` — Contains user and book identifiers, ratings, textual reviews and associated review metadata.

These datasets serve as the basis for the network analysis and natural language processing components of this project.

## Reproducibility

Given the size of the original datasets, they have not been uploaded to this repository. To reproduce the analysis, download both files from the aforementioned data source and place them within this directory, retaining their original filenames and compressed formats.
