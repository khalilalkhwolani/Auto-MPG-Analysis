# Auto MPG Analysis — Lab 14 and Lab 15

King Khalid University | 2323 CIS — Introduction to Data Science

Student named in the supplied notebooks: **Juman Mohammed (جومان محمد)**.

**398 vehicles · 3 visualizations · 12/12 evaluation checks passed**

[Lab 14: Analysis](notebooks/Lab14.ipynb) · [Lab 15: Evaluation](notebooks/Lab15.ipynb) · [Presentation](presentation/Auto-MPG-Presentation-Juman-Mohammed.pptx) · [Review and remaining work](REVIEW_NOTES.md)

An exploratory study of historical vehicle fuel efficiency, with reproducible preparation steps, saved visualizations and an evaluation notebook.

## Objective
How does fuel efficiency (MPG) vary with vehicle weight and cylinder count in the Auto MPG dataset?

## Dataset and provenance
Source: [UCI Machine Learning Repository — Auto MPG](https://archive.ics.uci.edu/dataset/9/auto+mpg), Quinlan (1993), DOI: 10.24432/C5859H, as cited in the supplied notebooks.

The supplied raw data contain 398 rows and 9 columns, covering model years 1970–1982. The original `data/auto-mpg.data` is retained byte-for-byte. The earlier project discussion reports access on **November 29, 2026**; the supplied notebooks do not retain a download timestamp, so this date still needs student confirmation. No new source download was used during this review.

## Project structure
```text
Auto-MPG-Analysis/
├── README.md
├── REVIEW_NOTES.md
├── requirements.txt
├── notebooks/
│   ├── Lab14.ipynb
│   └── Lab15.ipynb
├── data/
│   ├── auto-mpg.data
│   └── cleaned_data.csv
└── outputs/
    ├── mpg_by_cylinders.csv
    └── figures/
        ├── mpg_distribution.png
        ├── mpg_by_cylinders.png
        └── weight_vs_mpg.png
```

## Run the project
1. Extract the complete ZIP, preserving its folders.
2. Install Python 3 and the dependencies from the project root:
   ```sh
   python -m pip install -r requirements.txt
   python -m jupyterlab
   ```
3. Open `notebooks/Lab14.ipynb`, restart its kernel, and run all cells in order.
4. Open `notebooks/Lab15.ipynb`, restart its kernel, and run all cells in order. Confirm **12 / 12** checks pass.

The notebooks locate files from either the project root or the `notebooks/` working directory. Keep the whole project together. After dependencies are installed, the included data allow offline execution. Lab 14 rewrites the cleaned CSV, grouped CSV and three figures; Lab 15 checks those outputs. Uploading an isolated notebook to Colab is insufficient: the full project folders must also be present.

## Preparation and results
Six missing horsepower values were replaced with the median, **93.5**. No duplicate rows were present. All 398 records were retained. Full year and origin labels were added, producing 11 columns in the cleaned data. MPG was grouped by cylinder count using count and mean.

- Average MPG: **23.51**; median: **23.0**.
- Middle 50% of MPG values: **17.5–29.0**.
- Four-cylinder cars have the highest mean MPG: **29.29**, across 204 cars.
- Eight-cylinder cars have the lowest mean MPG: **14.96**, across 103 cars.
- Weight–MPG correlation: **−0.832**.

The three plots show the MPG distribution, average MPG by cylinder count, and weight versus MPG. Lab 15 verifies cleaning, preservation of original values, transformations, aggregation, recorded metrics and figure presence.

## Limitations
These historical vehicles may not represent modern cars. Cylinder groups differ greatly in size (only 4 three-cylinder and 3 five-cylinder cars). Median imputation introduces estimated horsepower values. Correlation does not establish causation.

## Visual results

### Fuel efficiency distribution
![Distribution of fuel efficiency](outputs/figures/mpg_distribution.png)

### Comparison by cylinder count
![Average MPG by cylinder count](outputs/figures/mpg_by_cylinders.png)

### Relationship with vehicle weight
![Vehicle weight versus MPG](outputs/figures/weight_vs_mpg.png)

## Repository and access
Repository: [khalilalkhwolani/Auto-MPG-Analysis](https://github.com/khalilalkhwolani/Auto-MPG-Analysis).

The repository is public, as requested by its owner, and can be viewed without an invitation. GitHub account ownership does not establish academic authorship or individual team contributions.

## Team contributions and submission status
The supplied notebooks identify Juman Mohammed. They do not establish whether this is individual or group work, list other members, or document individual contributions. **The student/team must provide the actual membership and contribution statement before final submission.** No contributions or peer reviews have been invented.

The organized files, numerical checks and 12-slide presentation are complete. Presentation practice, the course CLO mapping, the access-date confirmation, and the contribution statement remain pending. See `REVIEW_NOTES.md`. The course manual itself was not supplied, so full rubric compliance and a grade cannot be certified.
