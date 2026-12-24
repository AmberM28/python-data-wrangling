# Metropolitan Museum Collection: Data Wrangling and Transformation

## Overview
This project explores the data preparation steps needed to make Metropolitan Museum collection metadata usable for analytical reporting. It emphasizes validating source records, handling missing values transparently, standardizing fields, and producing consistent summary tables.

## Data source
The original project used a Metropolitan Museum collection text export named `MetObjects.txt`. If that file is unavailable, the Met's public collection dataset is available through its [open data repository](https://github.com/metmuseum/openaccess). The public CSV may be a different version from the course export. The dataset is not included here.

## Methods
- Validate field counts with a CSV parser that respects quoted fields and multiline data.
- Report row counts, missing IDs, and duplicate IDs.
- Clean control characters and whitespace; compare missingness before and after cleaning.
- Map simple artist-gender labels without discarding compound categories.
- Group numeric object dates into historical ranges and build department-level pivot tables and cross-tabulations.
- Convert representable historical years to pandas timestamps and annual periods.
- Reconcile pivot and cross-tab totals to the original record count.

## How to run
1. Install the root requirements file.
2. Place `MetObjects.txt` or `MetObjects.csv` in this project's `data/` folder.
3. Open [museum_data_transformation.ipynb](museum_data_transformation.ipynb) in Jupyter and run all cells from this project folder.
4. Review the validation and summary outputs. If a malformed record is reported, investigate the original file before proceeding.

The notebook does not modify the original dataset. Its intermediate CSV is written to `data/MetObjects_repaired.csv`.

## Tools
Python, pandas, csv, pathlib, regular expressions, Jupyter Notebook.

## Limitations
Missing and compound metadata are retained as explicit categories; historical dates outside the pandas timestamp range remain numeric. Counts refer to records rather than unique objects. Source versions may differ. The original source file was not available when the notebook was prepared, so full-data execution still needs verification.

## Acknowledgment
Portfolio adaptation of graduate data wrangling coursework. Source collection metadata: The Metropolitan Museum of Art.
