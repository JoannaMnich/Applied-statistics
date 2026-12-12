# Applied Statistics Assessment

This repository contains my assessment submission for the **Applied Statistics** module. The project explores statistical distributions, relationships, and group comparisons on the classic Iris dataset using Python in a single Jupyter notebook (`problems.ipynb`). It is designed both to be read directly on GitHub and to be reproduced locally or in a cloud environment.

## Contents

```text
├── problems.ipynb     # Main assessment notebook with analysis, code, visualizations, and commentary
├── requirements.txt   # Python dependencies required to reproduce the environment
└── README.md          # Project overview, setup instructions, and usage guide
```

* `problems.ipynb` — Contains the full exploratory and statistical analysis, including problem explanations, Python implementations, plots, outputs, and interpretations.
* `requirements.txt` — Lists the Python packages needed to run the notebook.
* `README.md` — Provides documentation on the structure, setup, and execution of the project.

## Getting Started & Running the Notebook

You can view the rendered notebook directly on GitHub or open it in **nbviewer** / **Google Colab** for quick inspection. To run `problems.ipynb` yourself:

### Option 1: Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/JoannaMnich/Applied-statistics
   cd Applied-statistics
   ```
2. Ensure Python versions is installed (for example via `uv`, Anaconda, or a standard Python installation) and create/activate a virtual environment if desired.
3. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Open `problems.ipynb` in **Visual Studio Code** (with the Python and Jupyter extensions), **Jupyter Notebook**, or **JupyterLab**, select your Python interpreter/kernel, and choose **Restart & Run All** (or *Restart Kernel and Run All*).

### Option 2: View or Run in the Browser

* **GitHub:** Click `problems.ipynb` in the repository to view static rendered cells and outputs.
* **nbviewer:** Paste the repository or notebook URL into [nbviewer](https://nbviewer.org/) for an alternative static view.
* **Google Colab:** Open the notebook in [Google Colab](https://colab.research.google.com/) if you prefer running cells in a hosted environment (note that you may need to ensure any required packages from `requirements.txt` are available in the Colab session).

## Dependencies

Key Python packages listed in `requirements.txt` include:

* `numpy` — numerical arrays and mathematical operations
* `pandas` — data manipulation and tabular data structures
* `matplotlib` — core plotting and data visualizations
* `seaborn` — statistical data visualization
* `statsmodels` — statistical modeling and inference tools

## Results and Approach

The notebook presents an exploratory and statistical analysis of the classic Iris dataset, with a primary focus on **petal length** and **petal width** characteristics:

* **Distributions:** Examines data distributions using histograms overlaid with normal curves.
* **Relationships & Correlation:** Investigates linear relationships and correlation coefficients both globally across the dataset and separately per species.
* **Pairwise Comparisons:** Uses independent-samples t-tests to evaluate differences between groups.
* **Multi-Group Comparison:** Applies a one-way ANOVA to compare group means simultaneously while accounting for multiple comparisons and Type I error control.

## Notes and Limitations

* **Python version:** Developed and tested with Python 3.12.9 (ensure you use a compatible Python 3 release supported by the packages in `requirements.txt`; update this note if you target a specific minor version).
* **Licence:** This repository is an academic assessment submission; institutional guidelines apply regarding reuse, licensing, and distribution.
* **Dataset & statistical assumptions:** The Iris dataset is a classic benchmark dataset used here to demonstrate statistical workflows and hypothesis testing rather than to make domain claims about botanical field sampling. Parametric tests such as t-tests and one-way ANOVA rely on assumptions (such as independence, normality within groups, and homogeneity of variance), which should be kept in mind when interpreting results.

## About the Author

I am a student studying applied statistics and data analytics. This project demonstrates practical application of statistical methods, data visualization, and reproducible workflows in Python and Jupyter notebooks.