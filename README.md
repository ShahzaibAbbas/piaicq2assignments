# PIAIC Quarter 2 assignments

The notebooks expect the course datasets in their working directories. Start Jupyter from the repository root unless the notebook specifies a Colab directory.

| Notebook | Required input |
| --- | --- |
| [Car price prediction](Car_Price_Prediction_assignment1.ipynb) | `CarPrice_Assignment.csv`. The first cells mount Google Drive in Colab and change to `/content/drive/MyDrive/AI_assignment/`. For a local Jupyter run, skip those setup cells and put the CSV beside the notebook. |
| [Concrete strength](Compressive_Strength_Concrete2.ipynb) | `compresive_strength_concrete.csv` for model training. The final prediction cell reads `new_data.csv` with a header. Use `cement`, `slag`, `flyash`, `water`, `super`, `coarseagg`, and `fineagg` in that order. It writes `new_data_predictions.csv` and uses the standalone `joblib` package. |
| [Credit card fraud detection](Credit_Card_Fraud_Detection_assignment3.ipynb) | `creditcard.csv`. The notebook identifies the dataset in its setup cell. |
| [Flower recognition](Flowers_Recognition4.ipynb) | JPEGs under `flowers/daisy/`, `flowers/dandelion/`, `flowers/rose/`, `flowers/sunflower/`, and `flowers/tulip/`. The optional external-image section expects one `<class>_from_internet.jpg` per class beside the notebook. |
| [Ionosphere exploration](Ionosphere_Assignment5.ipynb) | `ionosphere_processed.csv`, with its saved index column. |

For the flower notebook, use a Python version supported by TensorFlow and install dependencies into your notebook environment.

```shell
python -m pip install jupyterlab numpy pillow matplotlib scikit-learn tensorflow
python -m jupyterlab
```

Run the cells in order to generate a new `flowers-best.weights.h5` checkpoint and refresh the saved example outputs.
