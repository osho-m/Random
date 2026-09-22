# Machine-learning notebook notes

An exploratory collection of short notebooks covering probability, classical machine learning, neural networks, and natural-language processing. Each notebook is independent and can be opened in JupyterLab or Jupyter Notebook.

## Notebook guide

| Notebook | Focus |
| --- | --- |
| `bernoulli_distribution.ipynb` | Visualizes and explores the Bernoulli distribution with SciPy. |
| `Classification Model Evaluation.ipynb` | Builds and evaluates a text classifier from a CSV dataset. |
| `Flow of  Neural Network.ipynb` | Introduces a simple TensorFlow-based neural-network workflow. |
| `Process of NLP.ipynb` | Walks through text preprocessing, feature extraction, and classification. |
| `Save a Machine Learning Model.ipynb` | Fits a linear-regression model and serializes it with `pickle`. |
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
