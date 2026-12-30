# CSCI441 · NVDA Stock Direction Prediction

A collaborative university machine learning project that explores whether historical NVDA prices and technical indicators can predict next-day price direction. The notebook compares supervised classifiers and uses K-means to explore the structure of the data.

**Team** — Yousef Kahwaji, Ahmad Akoum, and Mohammad Al Dirani. The original source and commit history are preserved through the [upstream repository](https://github.com/liuYousefKahwaji/CSCI441Project) and GitHub fork relationship.

- [Main.ipynb](Main.ipynb) contains the Python analysis, model training, and evaluation.
- The [project report](CSCI441%20-%20NVDA%20Price%20Prediction.docx) and [presentation](CSCI441%20Project%20Presentation.pptx) describe the coursework and results.

To run the notebook, install Jupyter and the libraries used in the project.

```sh
pip install jupyter numpy pandas matplotlib scikit-learn ta yfinance
jupyter notebook Main.ipynb
```

The notebook retrieves historical prices through yfinance. The upstream project does not include an open-source license.
