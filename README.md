# Intelligent Job Recommendation and CV Personalization System Using Large Language Models

The system ranks IT job vacancies for a given CV with Sentence-BERT, compares it with a BM25 keyword baseline, and adapts the CV to a selected job with a large language model (Gemini).

## Structure

- `docs/` - thesis chapters (PDF)
- `data/raw/` - original datasets
- `data/processed/` - processed data
- `data/samples/` - small previews of the processed data
- `data/splits/` - ids of the validation and test CVs
- `data/docs/` - data README and codebook
- `notebooks/` - notebooks with all processing steps and experiments
- `models/` - BM25 index and Sentence-BERT vectors (created by notebook 03, not stored in the repository)
- `tables/` - result tables used in the thesis
- `figures/` - figures used in the thesis

## Data

The raw Parquet files and processed CSV files are larger than the GitHub file limit and are not stored in the repository. Download the two Parquet files from the links in `data/docs/README.md` and put them here:

```
data/raw/djinni_candidates/train-00000-of-00001.parquet
data/raw/djinni_jobs/train-00000-of-00001.parquet
```

## Gemini API key

The CV adaptation in notebooks 03 and 04 uses the Gemini API. Create a `.env` file in the project root:

```
GEMINI_API_KEY=your_key
GEMINI_MODEL=gemini-3.6-flash
```

The `.env` file is not stored in the repository. Without it, the adaptation steps are skipped. The free tier allows only a few requests per day, so the adaptation of the 30 test CVs in notebook 04 may need more than one day.

## Running

```
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

Run notebooks in order:

1. `01_data_selection.ipynb` - selects the IT part of the data (Chapter 3)
2. `02_data_cleaning.ipynb` - cleans and normalizes the texts (Chapter 4)
3. `03_models.ipynb` - builds the BM25 index and Sentence-BERT vectors, chooses BM25 settings on the validation CVs (Chapter 6)
4. `04_results.ipynb` - final results on the test CVs and CV adaptation (Chapter 7)

Sentence-BERT vectors were built on an NVIDIA GeForce RTX 5070. On a CPU the notebooks also work, but notebook 03 is much slower. For a GPU, install the CUDA version of PyTorch as described on https://pytorch.org.
