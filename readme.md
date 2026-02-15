# Reddit Data Pipeline

This project builds an end-to-end Reddit analysis pipeline:
- Scrape posts from selected subreddits (no API key required).
- Store raw post data in SQLite.
- Post-process text (cleaning, masking, keyword/topic extraction, optional OCR).
- Generate embeddings.
- Cluster posts and create cluster visualizations.
- Run an automated periodic pipeline with interactive cluster search.

## Project Structure

- `reddit_scraper.py`: Scrapes posts from Reddit JSON endpoints into SQLite.
- `sqlite_db.py`: Creates database schema and inserts posts.
- `process.py`: Normalizes/cleans raw post fields.
- `post_process.py`: Enriches stored posts (cleaned text, keywords, topics, OCR).
- `vector.py`: Generates text embeddings (`transformer` or `word2vec`).
- `cluster.py`: Runs KMeans clustering and saves plots.
- `automate.py`: Runs scrape -> process -> embed -> cluster on a schedule + interactive search.
- `summary.py`: Prints quick DB statistics.
- `view.py`: Run ad-hoc SQL queries against the SQLite DB.
- `config.json`: Runtime configuration (subreddits, request limits, timeouts, etc.).

## Requirements

- Python 3.10+ (tested on newer Python versions as well)
- SQLite (bundled with Python)
- Recommended virtual environment

Install dependencies:

```bash
pip install numpy matplotlib scikit-learn sentence-transformers
```

Optional (OCR support in `post_process.py`):

```bash
pip install pillow pytesseract
```

Also install Tesseract OCR on your system if you want OCR extraction enabled.

## Configuration

Edit `config.json` to control:
- `DEFAULT_SUBREDDITS`
- `SORT_OPTIONS`, `TIME_FILTERS`
- request limits and retries
- timeout settings
- database file and user-agent

Important: `config.json` must be valid JSON (double quotes, no `KEY = value` syntax).

## How To Run

### 1. Scrape Reddit Posts

```bash
python reddit_scraper.py --posts 5000
```

Optional arguments:
- `--subreddits python,datascience,technology`
- `--timeout 600`
- `--db my_data.db`

### 2. Post-process Data

```bash
python post_process.py --db reddit_posts.db --skip-ocr
```

Remove `--skip-ocr` to enable OCR (if dependencies/tools are installed).

### 3. Generate Embeddings

```bash
python vector.py --db reddit_posts.db --method transformer
```

Methods:
- `transformer` (default)
- `word2vec`

### 4. Cluster Posts + Visualize

```bash
python cluster.py --db reddit_posts.db --clusters auto
```

You can also set a fixed `k`:

```bash
python cluster.py --db reddit_posts.db --clusters 5
```

Outputs include:
- `cluster_scatter.png`
- `cluster_sizes.png`
- `cluster_elbow.png` (when using auto-k search)

### 5. Fully Automated Mode

Runs the full pipeline periodically and lets you query matching clusters interactively.

```bash
python automate.py 5 --posts 500 --clusters 5
```

Example with custom subreddits:

```bash
python automate.py 5 --subreddits tech,science,python
```

## Useful Utilities

Print summary stats:

```bash
python reddit_scraper.py --posts 200 --db reddit_posts.db
```

Run SQL directly on the DB:

```bash
python view.py "SELECT subreddit, COUNT(*) AS c FROM posts GROUP BY subreddit ORDER BY c DESC LIMIT 10"
```

## Database Notes

Main table: `posts`

Base fields are created by `sqlite_db.py`, and enrichment columns (for processed text, embeddings, clustering) are added by later stages if missing.

Primary key:
- `post_id` (deduplication is handled with `INSERT OR IGNORE`).

## Troubleshooting

- `JSONDecodeError` at startup:
  - Check `config.json` is valid JSON.
- `No embedded posts found`:
  - Run `vector.py` before `cluster.py`.
- OCR not working:
  - Install `pillow`, `pytesseract`, and system `tesseract`.
- Empty results:
  - Increase `--posts`, timeout, or add more subreddits.

## Typical End-to-End Commands

```bash
python reddit_scraper.py --posts 5000
python post_process.py --db reddit_posts.db --skip-ocr
python vector.py --db reddit_posts.db --method transformer
python cluster.py --db reddit_posts.db --clusters auto
```
