# Netflix Content Analysis

![Chart](images/titles_added_per_year.png)

Kaggle Notebook: https://www.kaggle.com/code/reddreddington/notebook-netflix-catalog-analysis

## PROBLEM

Netflix contains thousands of Movies and TV Shows from different countries, years, and audience categories.

This project explores the Netflix catalog to answer several questions:

  - Are there more Movies or TV Shows?

  - How did Netflix's catalog grow over time?

  - How do ratings differ between Movies and TV Shows?

  - Which countries contribute the most content?

  - When were most Netflix titles released?

  - How long are Netflix movies?

  -  How long does it take a title to reach Netflix after release?



## DATA SOURCE

### Dataset:

Netflix Titles Dataset

### Source:

https://www.kaggle.com/datasets/shivamb/netflix-shows

The dataset includes:

- Title
- Type
- Country
- Rating
- Release Year
- Date Added
- Duration
- Genre
- Description



## DATA DEFINITIONS AND ASSUMPTIONS

### Important Dataset Fields

- `type`: Identifies whether a title is a Movie or TV Show.
- `release_year`: Year the title was originally released.
- `date_added`: Date the title was added to Netflix.
- `rating`: Content maturity classification.
- `country`: Country or countries associated with a title.
- `duration`: Movie runtime or number of TV Show seasons.
- `listed_in`: Categories or genres assigned to a title.

### Data Cleaning Decisions

- Duplicate records were checked and removed.
- Missing director, cast, country, and rating values were replaced with "Unknown".
- Date values were converted into datetime format.
- Misplaced duration values were corrected.
- Movie durations and TV Show seasons were separated into numerical values and units.
- Additional columns were created to support analysis.

### Analytical Assumptions

- Each dataset record represents one catalog title.
- Content additions are measured using `date_added`.
- Release years represent original release dates, not Netflix addition dates.
- Country counts represent catalog associations rather than production volume.
- The dataset does not provide viewership or audience engagement statistics.



## METHODS

### Data Cleaning

The raw dataset was cleaned using Python and Pandas.

Cleaning included:
- Handling missing values
- Parsing dates
- Fixing duration values
- Validating ratings
- Creating derived features

Examples:

`year_added`
`years_to_netflix`
`duration_value`


### ETL Pipeline

The cleaned data was loaded into PostgreSQL using:
- SQLAlchemy
- Psycopg
- PostgreSQL

The pipeline follows three stages:

1. Extract
2. Transform
3. Load


### Analysis Techniques

The project used:
- GroupBy Analysis
- Pivot Tables
- Correlation Analysis
- Conditional Probability
- Bayes' Theorem
- Descriptive Statistics
- Visualizations


Tools used:
- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- PostgreSQL
- Jupyter Notebook



## FINDINGS

### Movies vs TV Shows

Movies dominate the Netflix catalog.
- Movies: 6,131
- TV Shows: 2,676

Movies represent approximately 69.6% of all titles.


### Ratings

TV-MA is the most common rating.
- TV-MA: 3,207 titles
- Approximately 36.4% of the catalog


### Catalog Growth
Netflix content additions increased through 2019 before declining.

Example:
2017 → 1,164
2018 → 1,625
2019 → 1,999
2020 → 1,878


### Countries
The United States and India contribute a large share of the catalog.


### Movie Durations
Movie durations are centered around a typical feature-length range.

- Mean = 99.56 min
- Median = 98 min  
- Std = 28.29 min


### Time to Netflix
The median title appeared on Netflix approximately one year after its release.

- Median = 1 year
- Mean   = 4.69 years



## LIMITATIONS

1.The dataset contains title counts rather than popularity metrics.
2.Country information may contain multiple countries for one title.
3.Some source records required cleaning.
4.Correlation does not imply causation.
5.The final year may contain incomplete data.



## HOW TO REPRODUCE

1. Create a Virtual Environment
 ```python -m venv .venv```

2. Activate the Environment
 ```.venv\Scripts\activate```

3. Install Dependencies
 ```pip install -r requirements.txt```

4. Download the Dataset
 Download:

 `netflix_titles.csv`
 from:

 https://www.kaggle.com/datasets/shivamb/netflix-shows

 Place it in:

 `netflix-catalog-analysis/`

5. Run the Entire Analysis
 ```python reproduce.py```

 This automatically:

 - Validates the raw dataset
 - Cleans the data
 - Checks the cleaned dataset
 - Executes the notebook from top to bottom
 - Generates an HTML report
 - Output:

 `netflix_report.html`

6. Optional: Load into PostgreSQL
 ```python reproduce.py --with-db```

 Before running this option:

 1.Copy:

 `.env.example`

 to:

 `.env`

 2.Set your PostgreSQL credentials.

 The script will then:

 - Clean the data
 - Validate the cleaned dataset
 - Load the cleaned data into PostgreSQL
 - Execute the notebook
 - Generate the HTML report



## PROJECT STRUCTURE


```text
netflix-catalog-analysis/
│
├── images/
├── pipeline/
├── sql/
│
├── .env.example
├── .gitignore
├── clean_netflix.py
├── image-1.png
├── image.png
├── netflix_clean.csv
├── netflix_main_analysis.ipynb
├── netflix_report.html
├── netflix_titles.csv
├── README.md
├── reproduce.py
└── requirements.txt
```


## FUTURE WORK

Possible extensions:
- Genre Analysis
- Cast Analysis
- Director Analysis
- Recommendation Systems
- Power BI Dashboard
- Tableau Dashboard
- Machine Learning Models



## AUTHOR

 Redd

 AI Engineer Journey



## COMMUNITY FEEDBACK AND IMPROVEMENTS

### Feedback Received

Following publication on Zindi, community member AWEsome639 provided constructive feedback on the project.

The recommendations included:

- Clearly documenting dataset definitions and assumptions.
- Explaining how duplicates and missing values were handled.
- Exploring trends in release years, genres, and age ratings.
- Comparing patterns between Movies and TV Shows.
- Considering director and cast relationships.
- Maintaining reproducibility across notebook sections.
- Clearly communicating dataset limitations.

### Improvements Identified

The feedback highlighted opportunities to strengthen the project's documentation and analytical depth.

Priority improvements include:

1. Expanding the explanation of data cleaning decisions.
2. Documenting assumptions used during analysis.
3. Reviewing existing visualizations for clarity.
4. Ensuring notebook charts can be reproduced independently.

### Future Improvements

- Genre distribution analysis.
- Director and cast relationships.
- Additional Movie vs TV Show comparisons.
- Improved visual storytelling.
- Expanded statistical analysis.

