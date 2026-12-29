# Chapter 18 · Recommendation Systems with PyTorch

Run the notebooks in chapter order. Both exercises work on a Google Colab CPU runtime.

1. [Rank movies with PyTorch](01_movielens_recommendations.ipynb) · [Open in Colab](https://colab.research.google.com/github/arj7192/MasteringPyTorchV3/blob/main/Chapter18/01_movielens_recommendations.ipynb). Predict ratings with two embedding tables, look at the movies that model recommends, then compare it with a popularity baseline and a model trained for ranking. The notebook checks that previously rated movies stay out of the list and that the titles follow their scores.
2. [Share and place embedding tables with TorchRec](02_torchrec_embedding_tables.ipynb) · [Open in Colab](https://colab.research.google.com/github/arj7192/MasteringPyTorchV3/blob/main/Chapter18/02_torchrec_embedding_tables.ipynb). Pool variable-length movie histories, check the vectors against plain PyTorch, and calculate how to place two larger tables on hypothetical workers. The example runs without a GPU or MovieLens.

## Running locally

For MovieLens, use a Python environment with PyTorch, pandas, NumPy, Matplotlib, certifi, and Jupyter. The notebook downloads MovieLens Latest Small from GroupLens on first run. See the [dataset README](https://files.grouplens.org/datasets/movielens/ml-latest-small-README.html) for citation and usage terms.

The TorchRec notebook uses Linux with Python 3.10–3.13. Its first cell installs the matched CPU packages in a temporary environment. On macOS or Windows, open that notebook in Colab. Run each notebook from top to bottom.
