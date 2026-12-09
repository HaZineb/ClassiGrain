# ClassiGrain

ClassiGrain compares four machine learning classifiers for identifying seven dry bean varieties from 16 numerical shape and size features. We completed the project as a team in **June 2026** at the **École Marocaine des Sciences de l’Ingénieur (EMSI)**.

## My personal contributions

My work focused on the first part of the project, the exploratory analysis.

- Introduced the dataset and framed the classification problem.
- Described the variables and the morphological characteristics they represent.
- Explored the class distribution, feature distributions, and relationships between variables.
- Produced descriptive statistics and summarized and interpreted the exploratory findings.

The class distribution from the original exploratory analysis shows that DERMASON is the most frequent class and BOMBAY the least frequent.

![Counts for the seven dry bean classes](docs/images/dry-bean-class-distribution.png)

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

The original confusion matrices show how errors are distributed across the seven classes for each of the four team models.

![Confusion matrices for logistic regression, KNN, decision tree, and random forest](docs/images/classifier-confusion-matrices.png)

## Files and reproduction

- [notebook.ipynb](notebook.ipynb) contains the executed analysis, model comparisons, and plots.
- [notebook.html](notebook.html) is the standalone HTML export. Download it and open it in a browser to view the report offline.
- [data/](data/) contains the original UCI files. The notebook reads [Dry_Bean_Dataset.xlsx](data/Dry_Bean_Dataset.xlsx).

With Python 3.11 and [uv](https://docs.astral.sh/uv/) available, run the following commands from the repository root. The notebook environment and its dependencies are recorded in `uv.lock`.

```bash
uv sync --locked --group notebook
uv run --locked --group notebook jupyter lab
```

Open `notebook.ipynb` and run the cells in order from the repository root.

## Data credit

Murat Koklu and Ilker Ali Ozkan provided the [Dry Bean dataset](https://doi.org/10.24432/C50S4B) through the UCI Machine Learning Repository under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
