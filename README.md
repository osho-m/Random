# Machine-learning notebook notes

An exploratory collection of short notebooks covering probability, classical machine learning, neural networks, and natural-language processing. Each notebook is independent and can be opened in JupyterLab or Jupyter Notebook.

## Notebook guide

| Notebook | Focus |
| --- | --- |
| `bernoulli_distribution.ipynb` | Visualizes and explores the Bernoulli distribution with SciPy. |
| [Classification Model Evaluation](Classification%20Model%20Evaluation.ipynb) | Classifies YouTube comments. See [how to plot the ROC curve from probabilities](docs/roc.md). |
| `Flow of  Neural Network.ipynb` | Introduces a simple TensorFlow-based neural-network workflow. |
| `Process of NLP.ipynb` | Walks through text preprocessing, feature extraction, and classification. |
| [Save a Machine Learning Model](Save%20a%20Machine%20Learning%20Model.ipynb) | Fits a linear model to student grades. See [how to check the saved model](docs/model-check.md). |
| `Video Game Sales Prediction Model .ipynb` | Explores video-game sales data and fits a regression model. |

## Environment

Start with a Python environment that includes Jupyter and the packages imported by the notebooks:

```bash
python -m venv .venv
# Activate .venv, then:
python -m pip install jupyterlab numpy pandas matplotlib seaborn scipy scikit-learn tensorflow nltk wordcloud
jupyter lab
```

The TensorFlow, NLTK, and WordCloud dependencies are only needed for the notebooks that import them; the probability and basic scikit-learn examples have a smaller dependency surface.

## Data files

The repository contains notebooks, not the CSV inputs referenced in several of them. Place the following files alongside the relevant notebook before running all cells:

| Notebook | Expected input filename |
| --- | --- |
| `Classification Model Evaluation.ipynb` | `Youtube01-Psy.csv` |
| `Process of NLP.ipynb` | `IMDB Dataset.csv` |
| `Save a Machine Learning Model.ipynb` | `student-mat.csv` |
| `Video Game Sales Prediction Model .ipynb` | `vgsales.csv` |

Review the licence and provenance of each dataset before downloading or redistributing it.

## Running a notebook

1. Launch JupyterLab from the activated environment and open one notebook at a time.
2. Select the environment's Python kernel, add any required CSV beside the notebook, and run cells from top to bottom.
3. For `Process of NLP.ipynb`, allow the first run to download NLTK stopwords when prompted.
4. Use **Restart Kernel and Run All Cells** after changing a dataset or preprocessing step so results are not mixed with stale variables.

## Check the probability plots without a CSV

Open [the Bernoulli notebook](bernoulli_distribution.ipynb) with SciPy and Matplotlib installed. At `p = 0.7` the probability mass at zero is 0.3 and at one is 0.7. The cumulative plot ends at 1 because it adds both probabilities. The last cell draws 100 samples, so the number of ones varies.

Several plotting cells set `p` back to `0.7`. To compare another value across all plots, keep the first assignment and remove the later assignments in a copy.

## Reproducibility and safety notes

- Results can change with the input-data version, package version, or randomized train/test split. Record those details when comparing runs.
- The notebooks are exploratory examples rather than a packaged training or deployment workflow; inspect preprocessing and evaluation choices before reusing them in another project.
- `Save a Machine Learning Model.ipynb` uses Python `pickle`. Only load serialized model files you trust, because unpickling untrusted data can execute code.
