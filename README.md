# Pairwise YouTube Annotator

A lightweight web app for pairwise video labeling and comparison. Video pairs are sampled randomly from `data/video_ids.csv`, questions alternate between right-leaning and left-leaning, and annotations (including per-video political flags) are saved to an SQLite database (`data/annotations.db`).

![Screenshot](data/example.png)

## Quick Start

### 1. Prerequisites
Ensure you have [uv](https://docs.astral.sh/uv/) (or Python 3.14+ with `pip`) installed.

### 2. Configuration
Create a `.env` file in the root directory with your access code:
```env
CODE="your_access_code"
```

### 3. Install dependencies
Using `uv`:
```bash
uv sync
```

Or using `pip`:
```bash
pip install -r requirements.txt
```

### 4. Run Locally
Start the FastAPI server:
```bash
uv run fastapi dev src/main.py
```
Open **[http://localhost:8000](http://localhost:8000)** in your browser.

### 5. Export Annotations
The notebook [nbs/db_to_parquet.ipynb](nbs/db_to_parquet.ipynb) converts `data/annotations.db` into `data/annotations.parquet` with columns `category_name`, `coder_id`, `top_video_id`, `bottom_video_id`, `human_label`, `is_political_top`, and `is_political_bottom`.

---

## Project Structure

```text
├── data/
│   ├── video_ids.csv       # YouTube video IDs and metadata
│   ├── annotations.db      # SQLite database of submitted annotations (gitignored)
│   ├── annotations.parquet # Exported Parquet dataset
│   └── example.png         # Screenshot of the annotation interface
├── nbs/
│   └── db_to_parquet.ipynb # Export SQLite annotations to Parquet
├── src/
│   ├── index.html          # Access code gate, instructions, and Coder ID entry
│   ├── pairs.html          # Pairwise comparison interface
│   ├── script.js           # Frontend logic, progress bar, and submissions
│   ├── style.css           # Styling
│   └── main.py             # FastAPI backend & static file server
├── .env                    # Secret access code (gitignored)
├── pyproject.toml          # Project metadata & dependencies
└── requirements.txt        # Exported pip requirements
```
