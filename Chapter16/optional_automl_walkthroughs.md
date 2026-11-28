# Two optional AutoML walkthroughs

In the main exercise, we write the PyTorch training loop and decide what Optuna can change. Here, let us see what happens when we hand more of that work to a library. We will use scikit-learn’s built-in handwritten digits. Each digit has 64 pixel values, so we can give AutoGluon a table with 64 feature columns or give AutoKeras an 8 × 8 image with one channel. Both examples use separate training, validation, and test sets.

Run each example in a fresh Python environment with PyTorch already installed. Both examples use the CPU. Scikit-learn ships the data with the package, so there is no separate dataset download.

## Trying a neural network and a random forest with AutoGluon

Install the tabular module with `python -m pip install autogluon.tabular==1.6.3`. We will give `TabularPredictor` a table, name the column it needs to predict, and ask it to consider two model families. A random forest combines predictions from several decision trees. The `NN_TORCH` entry asks AutoGluon to train a PyTorch neural network. AutoGluon can also fit a weighted ensemble, which combines predictions from the candidate models.

```python
from pathlib import Path
from tempfile import TemporaryDirectory

from autogluon.tabular import TabularPredictor
from sklearn.datasets import load_digits
from sklearn.model_selection import train_test_split

features, target = load_digits(return_X_y=True, as_frame=True)
rows = features.assign(digit=target)
train_rows, test_rows = train_test_split(
    rows, test_size=0.2, stratify=rows["digit"], random_state=16
)
train_rows, val_rows = train_test_split(
    train_rows, test_size=0.25, stratify=train_rows["digit"], random_state=16
)

with TemporaryDirectory() as run_dir:
    predictor = TabularPredictor(
        label="digit", eval_metric="accuracy", path=Path(run_dir) / "models"
    ).fit(
        train_data=train_rows,
        tuning_data=val_rows,
        time_limit=20,
        hyperparameters={"NN_TORCH": {"num_epochs": 12}, "RF": {"n_estimators": 30}},
        num_cpus=2,
        num_gpus=0,
    )
    print(predictor.leaderboard()[["model", "score_val"]].to_string(index=False))
    print(f"Held-out accuracy: {predictor.evaluate(test_rows)['accuracy']:.3f}")
```

Read the validation leaderboard before looking at the held-out accuracy. In our run, the weighted ensemble scored 96.7% on the validation rows, ahead of the random forest at 95.8% and the neural network at 87.5%. AutoGluon picked the ensemble, and it classified 345 of 360 held-out digits correctly. On a slower machine, AutoGluon may have time to finish fewer models. Raise the time limit if you want to see the rest of the leaderboard. [AutoGluon tabular documentation](https://auto.gluon.ai/stable/tutorials/tabular/tabular-essentials.html)

## Searching a small image model with AutoKeras

In a fresh environment or notebook kernel, run `python -m pip install autokeras==3.0.0 keras==3.12.0 keras-tuner==1.4.8 scikit-learn==1.9.1 six==1.17.0`. AutoKeras builds models using the Keras API. We will select PyTorch to do the tensor operations and training before importing either package. We give AutoKeras a convolutional block and let it try two variants with different numbers of filters. Each variant trains for two epochs so we can see the process quickly.

```python
import os
from tempfile import TemporaryDirectory

os.environ["KERAS_BACKEND"] = "torch"
os.environ["KERAS_TORCH_DEVICE"] = "cpu"

import autokeras as ak
import keras
import keras_tuner
import torch
from sklearn.datasets import load_digits
from sklearn.model_selection import train_test_split

assert keras.backend.backend() == "torch"
torch.set_num_threads(2)
keras.utils.set_random_seed(16)

data = load_digits()
images = data.images.astype("float32")[..., None] / 16.0
labels = data.target
train_images, test_images, train_labels, test_labels = train_test_split(
    images, labels, test_size=0.2, stratify=labels, random_state=16
)
train_images, val_images, train_labels, val_labels = train_test_split(
    train_images, train_labels, test_size=0.25, stratify=train_labels, random_state=16
)

with TemporaryDirectory() as run_dir:
    settings = keras_tuner.HyperParameters()
    settings.Fixed("optimizer", "adam")
    settings.Fixed("learning_rate", 0.01)
    image = ak.ImageInput()
    features = ak.ConvBlock(
        kernel_size=3,
        num_blocks=1,
        num_layers=1,
        max_pooling=False,
        separable=False,
        dropout=0.0,
    )(image)
    label = ak.ClassificationHead(dropout=0.0)(ak.Flatten()(features))
    search = ak.AutoModel(
        inputs=image,
        outputs=label,
        objective="val_accuracy",
        tuner="random",
        max_trials=2,
        seed=16,
        directory=run_dir,
        overwrite=True,
        hyperparameters=settings,
    )
    search.fit(
        train_images, train_labels,
        validation_data=(val_images, val_labels),
        epochs=2, batch_size=64, verbose=0,
    )
    for trial in search.tuner.oracle.get_best_trials(2):
        print(trial.trial_id, trial.status, trial.score, trial.hyperparameters.values)
    print("Held-out metrics:", search.evaluate(test_images, test_labels, verbose=0))
```

Each trial reports its validation accuracy and the settings it used. In our run, the model with 32 filters scored 95.6% on the validation set and the model with 16 filters scored 94.4%. The selected model classified 341 of 360 held-out digits correctly. We could give the search more room by trying more filters or training for more epochs. The numbers illustrate each call on this small exercise. Differences between AutoGluon and AutoKeras here also reflect the proposed models and training budgets. [AutoKeras AutoModel](https://autokeras.com/auto_model/)

Both examples ran on a Mac CPU with Python 3.12 and PyTorch 2.15.0. Use the Keras pin shown above for the AutoKeras example. We used Keras 3.12.0 because 3.15.1 rejects the class count passed by AutoKeras 3.0.0. Keras may print warnings about input structure or restoring optimizer state while still completing the search and scoring the held-out rows.
