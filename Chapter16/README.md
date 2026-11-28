# Chapter 16: PyTorch and AutoML

[Open the notebook in Colab](https://colab.research.google.com/github/arj7192/MasteringPyTorchV3/blob/main/Chapter16/optuna_digits.ipynb), select a CPU runtime, and run the cells in order. The setup cell installs any missing packages. The dataset is bundled with scikit-learn. No model downloads or API credentials are required.

For a local run, create a fresh environment with Python 3.12 and install the chapter's tested dependencies:

```bash
python -m pip install -r requirements.txt jupyterlab
jupyter lab optuna_digits.ipynb
```

The notebook writes four PNGs and a `run.json` record to `chapter16_outputs/` in the notebook's working directory. The record includes package versions, candidate settings, and validation losses. The chapter shows the results of one run. Results can vary across environments.

[Optional AutoML walkthroughs](optional_automl_walkthroughs.md) use AutoGluon and AutoKeras to take on more of the model selection. Use separate environments for those examples.
