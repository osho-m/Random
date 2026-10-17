# Plot a ROC curve from comment scores

[Classification Model Evaluation](../Classification%20Model%20Evaluation.ipynb) uses `CONTENT` as the comment and `CLASS` as the label. Its ROC cell passes the hard predictions to `roc_curve`. With only two predicted values, the curve shows at most one operating point between the endpoints.

To compare thresholds, start after the CSV load and split the raw text before fitting the vocabulary. This example assumes the labels are numeric 0 and 1.

```python
from sklearn import metrics
from sklearn.feature_extraction.text import CountVectorizer
from sklearn.model_selection import train_test_split
from sklearn.naive_bayes import BernoulliNB
from sklearn.pipeline import make_pipeline

train, test, y_train, y_test = train_test_split(
    data["CONTENT"], data["CLASS"], test_size=0.2, random_state=42
)
pipeline = make_pipeline(CountVectorizer(), BernoulliNB())
pipeline.fit(train, y_train)
positive = list(pipeline.classes_).index(1)
scores = pipeline.predict_proba(test)[:, positive]
print(metrics.roc_auc_score(y_test, scores))
metrics.RocCurveDisplay.from_predictions(y_test, scores)
```

For a confusion matrix, use `pipeline.predict(test)`. That gives one class per comment at the model's default decision threshold.
