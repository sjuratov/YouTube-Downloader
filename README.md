
# YouTube-Downloader

Small notebook-based tool to download YouTube videos to the `Downloads/` folder.

## Quick start

Checklist:
- Create the project environment using `uv` (uses `pyproject.toml` / `uv.lock`).
- Open and run `app.ipynb` to download videos.
- Supply the YouTube links as an array named `url` inside the notebook.

### 1) Create the environment with uv

If you don't already have the `uv` CLI installed, install it first (one-time):

```batch
pip install uv
```

Then create/sync the environment and install dependencies declared in this repo:

```batch
uv sync
```

This will create a virtual environment and install packages from `pyproject.toml`/`uv.lock`.

If you prefer to use an existing Python environment, activate it and run:

```batch
pip install -r requirements.txt
```

### 2) Run the notebook `app.ipynb`

Open `app.ipynb` in VS Code, Jupyter Notebook, or JupyterLab and run the cells. The notebook performs the download steps and saves files into the `Downloads/` folder in this repository.

Alternatively, run the notebook non-interactively (requires `jupyter`):

```batch
pip install jupyter
jupyter nbconvert --to notebook --execute app.ipynb --inplace
```

### 3) Pass YouTube URLs

Edit the first (or designated) Python cell in `app.ipynb` and set an array called exactly `url` containing the video links you want to download. Example:

```python
# Example: replace these with the videos you want to download
url = [
	"https://www.youtube.com/watch?v=EXAMPLE1",
	"https://youtu.be/EXAMPLE2",
]
```

Then run the notebook cells (Run -> Run All) and the notebook will process the list and download each video.

## Files of interest
- `app.ipynb` — the notebook that performs downloads.
- `pyproject.toml` / `uv.lock` — project dependencies (used by `uv sync`).
- `requirements.txt` — optional list of packages for manual pip installs.
- `Downloads/` — target folder where downloaded videos are saved.

## Notes
- The notebook expects a variable named `url` (a list of strings). Keep the name exactly `url` for the download cell(s) to detect it.
- Python 3.12+ is recommended as declared in `pyproject.toml`.

If you want, I can also add a small helper cell at the top of `app.ipynb` that creates a template `url` list and validates it; say the word and I'll insert it.
