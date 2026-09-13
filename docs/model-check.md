# Check a saved regression model

[Save a Machine Learning Model](../Save%20a%20Machine%20Learning%20Model.ipynb) reads `student-mat.csv` and predicts `G3`. If pandas shows one long column name, inspect the file's first line and set `sep` to its delimiter in `read_csv`.

## Keep the input order fixed

The notebook trains on a NumPy array. The serialized estimator therefore needs the columns in the same order on each run. To avoid the positional `drop` argument in the original cell, select the inputs explicitly.

```python
features = ["G1", "G2", "studytime", "failures", "absences"]
x = data[features].to_numpy()
y = data["G3"].to_numpy()
```

## Test the round trip

The save cell overwrites `pickle_model` in the working directory. After reloading your own file, compare both models on the same held-out rows before rerunning the split.

```python
predictions = model.predict(xtest)
np.testing.assert_allclose(predictions, linear_regression.predict(xtest))
for predicted, actual in zip(predictions[:5], ytest[:5]):
    print(f"Predicted {predicted:.2f}, observed {actual}")
```

The notebook's final loop indexes the arrays with `x`, the entire feature matrix. Pairing rows with `zip` prints one prediction and one observed grade per line.
