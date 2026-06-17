# SCC Generation and Ensemble Evaluation

This repository contains scripts for:

* generating SCC outputs from precomputed uncertainty measures,
* computing classifier and SCC statistics,
* evaluating ordered SCC pairs,
* selecting ordered SCC ensembles of sizes one, two, and three.

The uncertainty measures are calculated in a separate repository. This repository expects CSV files containing true labels, classifier predictions, and precomputed uncertainty or confidence values.

## Repository structure

```text
scc-generation-and-ensembles/
├── scripts/
│   ├── generate_scc_outputs.py
│   ├── summarize_classifier_and_scc_performance.py
│   ├── evaluate_ordered_scc_pairs.py
│   └── select_ordered_scc_ensembles.py
├── outputs/
├── README.md
├── requirements.txt
└── .gitignore
```

## Installation

Install the required Python packages with:

```bash
pip install -r requirements.txt
```

The required packages are:

* NumPy
* pandas
* openpyxl

The repository does not require PyTorch, TensorFlow, or Keras because classifier training and uncertainty calculation are performed separately.

## SCC generation

The `scripts/generate_scc_outputs.py` script creates SCC validation and test outputs from classifier predictions and precomputed uncertainty or confidence measures.

The script expects matching validation and test files with names such as:

```text
classifier_name_VAL.csv
classifier_name_TEST.csv
```

Each input CSV file must contain at least:

```text
true_label
predicted_label
```

It must also contain one or more uncertainty- or confidence-measure columns.

The generated SCC files use `-1` as the rejection value.

## Supported uncertainty measures

The SCC generator is currently configured for the uncertainty measures used in the image-classification experiments:

```python
UM_DIRECTION_DEFAULT = {
    "MaxProb Calculator": False,
    "Entropy Calculator": False,
    "AutoEncoder Loss (conv)": True,
    "Combined Calculator (ImageClassifier)": False,
    "Multiple Combined Calculator (6 - IrIrIrIrIrIr classifiers)": False,
}
```

The Boolean value specifies the direction of each measure:

* `True`: higher values indicate greater uncertainty or risk.
* `False`: higher values indicate greater confidence. The script converts confidence to risk using `risk = 1 - confidence`.

In this project, `Entropy Calculator` produces an entropy-derived confidence score rather than ordinary entropy. Therefore, its direction is set to `False`.

Measures that are already confidence scores bounded within `[0, 1]` are listed in:

```python
BOUNDED_CONF_01 = {
    "MaxProb Calculator",
    "Entropy Calculator",
}
```

## Using tabular datasets

Before processing a tabular dataset, update `UM_DIRECTION_DEFAULT` in `scripts/generate_scc_outputs.py`.

The dictionary must contain the exact uncertainty-measure column names found in the tabular input CSV files.

For example:

```python
UM_DIRECTION_DEFAULT = {
    "MaxProb Calculator": False,
    "Entropy Calculator": False,
    "AutoEncoder Loss (simple)": True,
    "Combined Calculator (XGBClassifier)": False,
}
```

Additional tabular combined measures can be added when they are present in the input files:

```python
UM_DIRECTION_DEFAULT = {
    "MaxProb Calculator": False,
    "Entropy Calculator": False,
    "AutoEncoder Loss (simple)": True,
    "Combined Calculator (XGBClassifier)": False,
    "Multiple Combined Calculator (3 - PeLsLn classifiers)": False,
    "Multiple Combined Calculator (4 - PePePePe classifiers)": False,
    "Multiple Combined Calculator (3 - DrRrGr classifiers)": False,
}
```

Only add measures that are present as columns in the input CSV files.

The main SCC-generation logic does not need to be changed when switching between image and tabular datasets. Only the uncertainty-measure names, directions, and bounded-measure definitions may need to be updated.

## Updating paths and experiment settings

Before running `scripts/generate_scc_outputs.py`, update the following values at the bottom of the script:

```python
tmp_folder="/home/users/user.name/path/to/input/files"
output_folder="/home/users/user.name/path/to/SCC_outputs"
alr_list=[0.01, 0.001, 0.0001]
```

* `tmp_folder` must point to the directory containing matching `*_VAL.csv` and `*_TEST.csv` files.
* `output_folder` specifies where the generated SCC validation and test CSV files will be saved.
* `alr_list` contains the acceptable loss-rate values used to generate the SCCs.
* Replace `user.name` and the example directories with paths that exist on your system.
* Update the ALR values according to the requirements of your experiment.

Other scripts accept their input and output paths through command-line arguments. Run a script with `--help` when supported to inspect its required arguments.

## Scripts

### `generate_scc_outputs.py`

Generates SCC validation and test predictions by:

1. reading classifier predictions and uncertainty measures,
2. converting uncertainty or confidence values into risk scores,
3. selecting a rejection threshold using validation data,
4. applying the selected threshold to validation and test predictions,
5. saving SCC outputs with rejected predictions represented by `-1`.

### `summarize_classifier_and_scc_performance.py`

Computes performance counts for:

* original classifiers,
* validation SCCs,
* test SCCs.

The results are saved in an Excel workbook.

### `evaluate_ordered_scc_pairs.py`

Evaluates every ordered SCC pair.

For an ordered pair `(SCC1, SCC2)`, the prediction from `SCC1` is used first. When `SCC1` rejects an input, the script uses the prediction from `SCC2`.

The script computes validation gain, validation drop, and omission metrics for validation and test data.

### `select_ordered_scc_ensembles.py`

Selects and evaluates ordered SCC ensembles containing one, two, or three SCCs.

For each input, the first non-rejected prediction in the selected SCC order is used.

The ensemble order is selected using validation data and then evaluated on test data.
