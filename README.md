# Handwritten Digit Classifier

This project trains a simple neural network to classify handwritten digits from the MNIST dataset. The model is built with TensorFlow/Keras in a Jupyter notebook.

## Project Files

- `handwrittendigitalclassification.ipynb` - main notebook for loading MNIST, training the model, evaluating accuracy, and testing predictions.
- `requirements.txt` - Python dependencies needed to run the notebook.
- `.gitignore` - ignores local caches, virtual environments, checkpoints, and generated model artifacts.

## Setup

Create and activate a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start Jupyter:

```bash
jupyter notebook
```

Then open `handwrittendigitalclassification.ipynb` and run the cells in order.

## What The Notebook Does

1. Loads the MNIST handwritten digit dataset from Keras.
2. Normalizes pixel values from `0-255` to `0-1`.
3. Builds a neural network with:
   - `Flatten` input layer for `28x28` images
   - `Dense(128, activation="relu")`
   - `Dense(10, activation="softmax")`
4. Trains the model for 10 epochs.
5. Evaluates predictions using accuracy score.
6. Plots training and validation loss/accuracy.

## Upload To GitHub

After installing Git on your machine, run:

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
git push -u origin main
```

Replace `YOUR_USERNAME` and `YOUR_REPOSITORY` with your GitHub username and repository name.
