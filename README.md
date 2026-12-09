# ClassiGrain

ClassiGrain compares four machine learning classifiers for identifying seven dry bean varieties from 16 numerical shape and size features. We completed the project as a team in **June 2026** at the **École Marocaine des Sciences de l’Ingénieur (EMSI)**.

## My personal contributions

My work focused on the first part of the project, the exploratory analysis.

- Introduced the dataset and framed the classification problem.
- Described the variables and the morphological characteristics they represent.
- Explored the class distribution, feature distributions, and relationships between variables.
- Produced descriptive statistics and summarized and interpreted the exploratory findings.

The team project also covered preprocessing, model training, classifier comparison, confusion matrices, and principal component analysis (PCA).

## Methodology and results

The notebook uses pandas, Matplotlib, and seaborn for exploration and scikit-learn for preprocessing and modeling. The modeling workflow uses a stratified train/test split and standardizes features using the training data. The evaluation compares accuracy, macro F1, and confusion matrices. PCA provides a two-dimensional view of the feature space.

The table reports the saved test-set results from the project notebook, rounded to two decimals.

| Model | Accuracy | Macro F1 |
| --- | ---: | ---: |
| Logistic regression | 92.14% | 93.35% |
| K-nearest neighbors | 91.66% | 92.93% |
| Decision tree | 89.20% | 90.81% |
| Random forest | 92.07% | 93.33% |

Logistic regression had the highest accuracy and macro F1 in this run, with random forest close behind. The classes are imbalanced, and several varieties overlap in their geometric characteristics. The reported scores reflect one saved split.

## Files and reproduction

- [notebook.ipynb](notebook.ipynb) contains the executed analysis, model comparisons, and plots.
- [notebook.html](notebook.html) is the standalone HTML export. Download it and open it in a browser to view the report offline.
- [Dry_Bean_Dataset.xlsx](Dry_Bean_Dataset.xlsx) is the file the notebook reads from the repository root.

With Python 3.11 and [uv](https://docs.astral.sh/uv/) available, run the following commands from the repository root. The explicit `--with` options make the notebook imports and the Jupyter interface available without editing the project manifest.

```bash
uv sync
uv run --with scikit-learn --with jupyterlab jupyter lab
```

Open `notebook.ipynb` and run the cells in order from the repository root.

## Data credit

Murat Koklu and Ilker Ali Ozkan provided the [Dry Bean dataset](https://doi.org/10.24432/C50S4B) through the UCI Machine Learning Repository under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
