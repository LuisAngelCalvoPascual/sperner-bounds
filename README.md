# Reproducibility files for Figure 1

This repository contains the code and numerical values used to reproduce Figure 1 of:

**On the minimum number of non-monochromatic simplices for Sperner labelings of a regular triangulation**  
PLOS ONE DOI: `10.1371/journal.pone.0356507`

For fixed `k = 4` and `q = 1, ..., 20`, the figure compares:

- the lower bound
  \[
  L_{k,q}=\binom{q+k-3}{k-2},
  \]
- and the number attained by the first-choice labeling
  \[
  U_{k,q}=q^{k-1}-(q-1)^{k-1}.
  \]

Thus, for `k = 4`,

\[
L_{4,q}=\binom{q+1}{2}, \qquad U_{4,q}=q^3-(q-1)^3.
\]

No external dataset is used. All values are generated directly from these formulas.

## Contents

- `generate_Figure1.ipynb`: executable Jupyter notebook.
- `figure1_data.csv`: numerical values in CSV format.
- `figure1_data.txt`: numerical values in tab-separated text format.
- `Fig1.png`: figure at 300 dpi.
- `Fig1.tif`: TIFF figure at 300 dpi with LZW compression.
- `Fig1.pdf`: vector PDF version.
- `requirements.txt`: Python dependencies.
- `DATA_AVAILABILITY_STATEMENT.txt`: suggested wording for PLOS ONE.
- `REPOSITORY_METADATA.txt`: suggested metadata for repository deposit.

## Run the notebook

```bash
python -m pip install -r requirements.txt
jupyter notebook generate_Figure1.ipynb
```

Run all cells from top to bottom. The notebook recreates the data and figure files in the current directory.

## Citation

Please cite the associated PLOS ONE article. See `CITATION.cff` for machine-readable citation metadata.
