# Deep Learning Object Detection — Paper Fetcher

A small utility to download PDF papers referenced in this repository's `README.md`.

The script `fetch_papers.py` parses this `README.md` for entries with a specific PDF link pattern and saves PDFs under a `papers/` directory organized by section headings (typically year headings like "## 2025").

**Features:**

- Organizes downloaded PDFs into `papers/<section>/` based on `##` headings in this `README.md`.
- Skips files that already exist (resume support).
- Sanitizes filenames to remove Windows-restricted characters.

**Requirements:**

- Python 3
- `requests` library

Install dependency:

```
pip install requests
```

**How it works:**

- The script reads this `README.md` and looks for section headings that contain `## 20` to create folders for each section.
- It searches lines containing the exact substring "[`[pdf]`]" and extracts the title and URL using a regex pattern.
- For each match it downloads the PDF and writes it to `papers/<section>/<paper>.pdf` unless the file already exists.

Expected markdown entry format (example):

- Title of Paper [`[pdf]`](https://example.com/paper.pdf)

If your entries use a different format, adjust `fetch_papers.py`'s regex accordingly.

**Usage:**

```
python3 fetch_papers.py
```

This will create a `papers/` folder alongside this repository and populate it with PDFs organized by the `##` headings found in this `README.md`.

**Notes & customization:**

- To change the README filename or output directory, edit the `filename` and `directory` variables near the top of `fetch_papers.py`.
- The script currently only downloads links matching the specific pattern; remove or modify the filtering if you want to fetch other links.

**Authors:** doodhwala, leezeeyee (from original script)

**License:** Use as you wish; add a license file if you need explicit terms.
