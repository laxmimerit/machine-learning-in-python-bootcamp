<div align="center">

# Machine Learning & Data Science for Beginners in Python

**The complete code, notebooks and datasets of the course, from your first line of Python to deep learning and NLP.**

[![Enroll in the course](https://img.shields.io/badge/Enroll-the%20full%20course-a435f0?style=for-the-badge)](https://kgptalkie.com/machine-learning)

![Python](https://img.shields.io/badge/Python-3.14-3776AB?logo=python&logoColor=white)
![uv](https://img.shields.io/badge/uv-project-DE5FE9?logo=uv&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-notebooks-F37626?logo=jupyter&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?logo=keras&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)

</div>

---

## About this repository

This repository holds every notebook and dataset used in the course
**[Machine Learning & Data Science for Beginners in Python](https://kgptalkie.com/machine-learning)**.
Each folder is one section of the course, and each notebook is one hands-on lesson you can run, change and explore
on your own computer.

The course starts from zero. You learn Python, then the data tools (NumPy, pandas and the plotting libraries), and then
build real machine learning models step by step: regression, classification, model tuning, tree models, boosting,
clustering, PCA, and an introduction to deep learning and NLP.

> 🎓 Watch the full video lessons, with every step explained, in the course: **https://kgptalkie.com/machine-learning**

## What you will learn

| Section | Folder | What you build |
|---|---|---|
| Set up your computer | [`01B-set-up-your-computer`](01B-set-up-your-computer) | Notebook basics: code and Markdown cells, running cells, run order |
| Python crash course | [`02-python-crash-course`](02-python-crash-course) | Types, strings, collections, loops, functions, dates and files |
| NumPy | [`03-numpy`](03-numpy) | Arrays, indexing, maths, shapes and array creation |
| pandas | [`04-pandas`](04-pandas) | Series, DataFrames, filtering, cleaning, groupby, merges, dates and stock data |
| Matplotlib | [`06-matplotlib`](06-matplotlib) | Line plots, plot types and layouts |
| Seaborn | [`07-seaborn`](07-seaborn) | Relational, categorical and distribution plots, pairs and correlation |
| pandas visualization | [`08-pandas-visualization`](08-pandas-visualization) | Plotting straight from a DataFrame |
| Plotly | [`09-plotly`](09-plotly) | Interactive charts with Plotly Express |
| Linear regression | [`11-linear-regression`](11-linear-regression) | Predicting California house prices |
| Logistic regression | [`12-logistic-regression`](12-logistic-regression) | Titanic survival: EDA, preparation, model and evaluation |
| Support vector machines | [`13-svm`](13-svm) | Breast cancer classification with SVM |
| Cross-validation and tuning | [`14-cross-validation-and-tuning`](14-cross-validation-and-tuning) | Regularization, cross-validation and hyperparameter search |
| K-nearest neighbours | [`15-knn`](15-knn) | Wine classification with KNN |
| Decision trees | [`16-decision-tree`](16-decision-tree) | Decision tree classifier and regressor |
| Random forest | [`17-random-forest`](17-random-forest) | Random forest classifier and regressor |
| Boosting | [`18-boosting`](18-boosting) | AdaBoost, XGBoost and CatBoost |
| K-means clustering | [`19-kmeans-clustering`](19-kmeans-clustering) | Customer segmentation, image segmentation and face clustering |
| Density clustering | [`20-density-clustering`](20-density-clustering) | DBSCAN and spectral clustering |
| Hierarchical clustering | [`21-hierarchical-clustering`](21-hierarchical-clustering) | Clustering stocks by their price moves |
| PCA | [`22-pca`](22-pca) | Dimensionality reduction on handwritten digits (MNIST) |
| Deep learning | [`23-deep-learning`](23-deep-learning) | A cat vs dog image classifier with Keras |
| NLP | [`24-nlp`](24-nlp) | Spam message classification |

## Repository structure

```text
.
├── 02-python-crash-course/     one folder per course section
│   ├── 01-....ipynb            one notebook per lesson
│   └── output/                 files the notebooks write (models, results)
├── ...
├── 24-nlp/
├── data/                       every dataset the notebooks read
├── pyproject.toml              the project and its libraries
├── uv.lock                     exact library versions, for the same setup everywhere
└── .python-version             the Python version (3.14)
```

## Getting started

The project uses [uv](https://docs.astral.sh/uv/), a fast Python package manager, so one command installs the exact
libraries the course uses. **No admin rights are needed:** Python, uv and the libraries all install for your user only.

### 1. Get the code

```bash
git clone https://github.com/laxmimerit/machine-learning-in-python-bootcamp.git
cd machine-learning-in-python-bootcamp
```

Or click **Code → Download ZIP** on this page and unzip it.

### 2. Install uv

**Windows** (PowerShell):

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

**macOS and Linux:**

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Close the terminal and open a new one, so the `uv` command is found.

### 3. Install the libraries

```bash
uv sync
```

uv downloads Python 3.14 if you don't have it, creates a `.venv` folder inside the project and installs every library
listed in `uv.lock`.

### 4. Open the notebooks

Open the project folder in [VS Code](https://code.visualstudio.com/) with the **Python** and **Jupyter** extensions,
open any notebook, and choose the `.venv` kernel at the top right. Then run the cells from top to bottom.

<details>
<summary><b>Behind a company network?</b></summary>

- If `uv sync` fails with a certificate error, run `uv sync --system-certs` so uv trusts your company's certificates.
- If your network uses a proxy, set it first, for example `HTTPS_PROXY=http://proxy.example.com:8080`.
- If the uv installer is blocked, `pip install uv` installs it as a Python package instead.

</details>

## Main libraries

`numpy` · `pandas` · `matplotlib` · `seaborn` · `plotly` · `scikit-learn` · `xgboost` · `catboost` · `keras` · `torch`
· `scipy` · `yfinance` · `datasets`

The full list with versions is in [`pyproject.toml`](pyproject.toml) and [`uv.lock`](uv.lock).

## About the instructor

**Laxmi Kant Tiwari** teaches machine learning, data science and AI at **KGP Talkie**.

- 🌐 Website: [kgptalkie.com](https://kgptalkie.com)
- 🎓 All courses: [kgptalkie.com/udemy-courses](https://kgptalkie.com/udemy-courses)
- 🧭 Learning paths: [kgptalkie.com/learning-paths](https://kgptalkie.com/learning-paths)
- ▶️ YouTube: [@kgptalkie](https://www.youtube.com/@kgptalkie)
- 💼 LinkedIn: [laxmimerit](https://www.linkedin.com/in/laxmimerit)

---

<div align="center">

If this repository helps you, please give it a ⭐ and join the full course at
**[kgptalkie.com/machine-learning](https://kgptalkie.com/machine-learning)**.

</div>
