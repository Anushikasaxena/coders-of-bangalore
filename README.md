# Coders of Bangalore — Parsing Data in Pure Python

A lightweight Python notebook project that loads a blank-line-separated text dataset (`initialdata.txt`), splits it into profile chunks, parses structured fields, and computes top creators by posts, followers, and category.

## Project Structure

- `initialdata.txt` — Raw profile blocks separated by blank lines
- `coders_of_bangalore.ipynb` — Step-by-step Jupyter notebook for loading, parsing, and analysis
- `README.md` — Project overview and usage guide

## How to Run

1. Add the profile data into `initialdata.txt`.
2. Open `coders_of_bangalore.ipynb` in VS Code or Jupyter Notebook.
3. Select the Python kernel and run all cells (`Shift + Enter`).

## Workflow Covered

- Loading raw text data with UTF-8 encoding
- Normalizing line endings (`\r\n` to `\n`) and splitting into profile chunks
- Parsing `key: value` lines and normalizing numeric metrics (`k`, `m`, commas)
- Finding maximum posts, maximum followers, and top profiles per category