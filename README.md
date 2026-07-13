# DePaul University Admission Analysis

An end-to-end data analytics project that cleans, explores, and visualizes university admission data to better understand applicant distribution, program demand, application sources, and admission outcomes.

This project was developed for **Excelerate Internship** and combines Python-based data preparation, exploratory data analysis, Tableau dashboarding, and a final business presentation.

## Project Objectives

The original admission dataset contained structural and data-quality issues, including missing values, inconsistent labels, redundant columns, and repeated applicant records. This project aims to:

- improve the structure and reliability of the admission data;
- create one analysis-ready record per applicant;
- identify applicant trends by country, region, program, intake, and source;
- examine admission and continuation outcomes;
- provide practical recommendations for recruitment and applicant support; and
- present the results through reproducible notebooks and an interactive Tableau dashboard.

## Repository Contents

```text
.
├── Dashboard University Admission Program.twb
├── Data Visualization.ipynb
├── Dataset Comparison Visualization.ipynb
├── DePaul_Data+-+DePaul_Data(8).csv
├── DePaul_cleaned_data(1).csv
├── University Analysis Presentation.pdf
├── University End to End Data Analysis.ipynb
└── README.md
```

| File | Description |
|---|---|
| `DePaul_Data+-+DePaul_Data(8).csv` | Original dataset containing **7,543 rows and 80 columns**. |
| `DePaul_cleaned_data(1).csv` | Analysis-ready dataset containing **4,999 unique applicant records and 36 columns**. |
| `University End to End Data Analysis.ipynb` | Main data-cleaning notebook covering data inspection, missing-value treatment, column standardization, type conversion, value correction, deduplication, feature creation, and export. |
| `Dataset Comparison Visualization.ipynb` | Compares selected distributions in the raw and cleaned datasets, including city and region results. |
| `Data Visualization.ipynb` | Exploratory visualizations for colleges, countries, intake programs, application sources, and applicant continuation. |
| `Dashboard University Admission Program.twb` | Tableau workbook containing the final admission dashboard, KPI cards, filters, and applicant-distribution charts. |
| `University Analysis Presentation.pdf` | Final presentation describing the business problem, methodology, findings, recommendations, dashboard, and presentation recording. |

## Data-Preparation Workflow

The main notebook follows this workflow:

1. **Load and inspect the raw dataset**
   - Review dataset dimensions, data types, column names, and missing values.

2. **Remove unusable and redundant fields**
   - Remove fully empty columns.
   - Remove duplicate or overlapping fields that contain the same information.

3. **Standardize the data**
   - Rename inconsistent column names.
   - Correct spelling, capitalization, formatting, and category inconsistencies.
   - Convert date, identifier, numeric, and categorical fields to suitable data types.

4. **Handle missing values**
   - Apply domain-based imputation where appropriate.
   - Preserve explicit labels such as `Not Provided`, `Not Specified`, or `Not Continue` when the absence itself is analytically meaningful.

5. **Consolidate duplicate applicant records**
   - Use `Reference_ID` as the applicant identifier.
   - Reduce repeated records into one row per applicant.
   - Preserve useful follow-up and campaign history through derived variables.

6. **Create derived features**
   - `Last_Followup_Date`
   - `Followup_Count`
   - `Caller_Name_History`
   - `Campaign_Count`
   - `Campaign_Action_History`
   - `Data_Extracted_Date`

7. **Export the cleaned dataset**
   - Produce the final dataset used for analysis and Tableau visualization.

## Key Findings

The cleaned dataset contains **4,999 applicants from 95 countries**.

### Applicant Distribution

- **India:** 2,687 applicants (**53.75%**)
- **United States:** 489 applicants (**9.78%**)
- **Ghana:** 412 applicants
- **Nigeria:** 361 applicants
- **Pakistan:** 257 applicants

The applicant base is international, but demand is highly concentrated in India.

### Most Applied Programs

| Rank | Program | Applicants |
|---:|---|---:|
| 1 | Business Analytics | 846 |
| 2 | Computer Science | 607 |
| 3 | Data Science | 337 |
| 4 | Health Informatics | 295 |
| 5 | Cybersecurity | 283 |

The strongest demand is concentrated in business, analytics, data, and technology-related programs.

### Application Sources

- **Non Study Group:** 4,211 applicants (**84.2%**)
- **Study Group:** 788 applicants (**15.8%**)

Non Study Group applications contribute approximately **5.3 times** as many applicants as Study Group applications.

### Admission Outcome

The dashboard identifies **1,806 admitted applicants**, representing an overall admitted rate of approximately **36.13%**.

## Tableau Dashboard

The Tableau workbook includes:

- total applicant, total admitted, admitted-rate, and country KPI cards;
- applicant trend by intake year;
- applications by program;
- applications by country;
- application-source distribution;
- country, city, college, intake, degree, term, and program views; and
- interactive dashboard filters.

Open `Dashboard University Admission Program.twb` with **Tableau Desktop** or **Tableau Public**.

> The workbook is a `.twb` file, so it stores workbook definitions rather than packaging every dependency. If Tableau cannot locate the original local data connection, reconnect the workbook to `DePaul_cleaned_data(1).csv` through **Data → Replace Data Source** or **Edit Connection**.

## Getting Started

### 1. Clone the repository

```bash
git clone <repository-url>
cd <repository-folder>
```

### 2. Create and activate a virtual environment

```bash
python -m venv .venv
```

Windows:

```bash
.venv\Scripts\activate
```

macOS or Linux:

```bash
source .venv/bin/activate
```

### 3. Install the Python dependencies

```bash
pip install jupyter pandas numpy matplotlib seaborn rapidfuzz missingno scipy scikit-learn imbalanced-learn xgboost catboost lightgbm
```

### 4. Align the dataset filenames

The notebooks currently reference these shorter filenames:

```text
DePaul_Data+-+DePaul_Data.csv
DePaul_cleaned_data.csv
```

Either update the `pd.read_csv()` paths inside the notebooks or rename the uploaded files:

```text
DePaul_Data+-+DePaul_Data(8).csv  →  DePaul_Data+-+DePaul_Data.csv
DePaul_cleaned_data(1).csv        →  DePaul_cleaned_data.csv
```

### 5. Run the notebooks

```bash
jupyter notebook
```

Recommended order:

1. `University End to End Data Analysis.ipynb`
2. `Dataset Comparison Visualization.ipynb`
3. `Data Visualization.ipynb`
4. Open the Tableau workbook
5. Review `University Analysis Presentation.pdf`

## Business Recommendations

Based on the analysis, the project recommends:

- running targeted recruitment campaigns in India and other high-performing countries;
- prioritizing programs with strong demand, especially analytics, computer science, data science, cybersecurity, and related technology fields;
- testing lower-cost campaigns, webinars, and online information sessions in lower-volume markets;
- assigning additional counselor support to major applicant markets;
- improving follow-up for applicants with incomplete documentation;
- using clear document checklists and deadline reminders;
- comparing conversion performance between Study Group and Non Study Group applicants; and
- reviewing admission conversion by country and program to identify weak points in the applicant journey.

## Tools and Technologies

- **Python**
- **Pandas and NumPy**
- **Matplotlib and Seaborn**
- **RapidFuzz**
- **Jupyter Notebook**
- **Tableau**

## Data Privacy and Responsible Use

The datasets contain fields that may include personally identifiable information, such as applicant names, email addresses, telephone numbers, and postal addresses.

Before publishing this repository publicly:

- confirm that you have permission to share the data;
- remove, mask, hash, or anonymize all personally identifiable information;
- consider excluding the original and cleaned CSV files from the public repository; and
- provide a synthetic or anonymized sample dataset for reproducibility.

A suitable `.gitignore` rule would be:

```gitignore
*.csv
```

Only use that rule when the CSV files should not be version-controlled.

## Limitations

- Findings depend on the quality and coverage of the supplied admission records.
- Applicant volume does not automatically indicate enrollment quality or campaign effectiveness.
- Application-source comparisons should be supplemented with conversion, cost, and enrollment data.
- The analysis is descriptive and does not establish causal relationships.
- Some workbook and notebook paths may require adjustment when the project is opened on another computer.

## Acknowledgment

Developed as part of the **Excelerate Internship — Team 3** university admission analysis project.
