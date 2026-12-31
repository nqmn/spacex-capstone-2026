# IBM Applied Data Science Capstone — SpaceX Falcon 9

**Author:** Mohd Adil Mokti  
**Course:** [IBM Applied Data Science Capstone](https://www.coursera.org/learn/applied-data-science-capstone)  
**Repository:** [nqmn/spacex-capstone-2026](https://github.com/nqmn/spacex-capstone-2026)

## Project overview

This project analyses historical SpaceX Falcon 9 launches and investigates whether launch, payload, orbit and booster-related features can help explain and predict first-stage landing outcomes. The workflow follows the IBM Applied Data Science Capstone sequence: data collection, web scraping, data wrangling, exploratory data analysis (EDA), SQL, geospatial analysis, interactive visual analytics and machine learning.

## Project notebooks

Open each notebook directly in GitHub or launch it in Google Colab.

| # | Project stage | GitHub notebook | Open in Colab |
|---:|---|---|---|
| 1 | SpaceX API data collection | [01 — API Data Collection](notebooks/01_spacex_api_data_collection.ipynb) | [Open in Colab](https://colab.research.google.com/github/nqmn/spacex-capstone-2026/blob/main/notebooks/01_spacex_api_data_collection.ipynb) |
| 2 | Historical launch data web scraping | [02 — Web Scraping](notebooks/02_spacex_web_scraping.ipynb) | [Open in Colab](https://colab.research.google.com/github/nqmn/spacex-capstone-2026/blob/main/notebooks/02_spacex_web_scraping.ipynb) |
| 3 | Data cleaning and wrangling | [03 — Data Wrangling](notebooks/03_spacex_data_wrangling.ipynb) | [Open in Colab](https://colab.research.google.com/github/nqmn/spacex-capstone-2026/blob/main/notebooks/03_spacex_data_wrangling.ipynb) |
| 4 | Exploratory data analysis and visualization | [04 — EDA Visualization](notebooks/04_spacex_eda_visualization.ipynb) | [Open in Colab](https://colab.research.google.com/github/nqmn/spacex-capstone-2026/blob/main/notebooks/04_spacex_eda_visualization.ipynb) |
| 5 | Exploratory data analysis with SQL | [05 — EDA with SQL](notebooks/05_spacex_eda_sql.ipynb) | [Open in Colab](https://colab.research.google.com/github/nqmn/spacex-capstone-2026/blob/main/notebooks/05_spacex_eda_sql.ipynb) |
| 6 | Launch-site mapping and geospatial analysis | [06 — Folium Launch Site Map](notebooks/06_spacex_folium_launch_site_map.ipynb) | [Open in Colab](https://colab.research.google.com/github/nqmn/spacex-capstone-2026/blob/main/notebooks/06_spacex_folium_launch_site_map.ipynb) |
| 7 | First-stage landing prediction | [07 — Machine Learning Prediction](notebooks/07_spacex_machine_learning_prediction.ipynb) | [Open in Colab](https://colab.research.google.com/github/nqmn/spacex-capstone-2026/blob/main/notebooks/07_spacex_machine_learning_prediction.ipynb) |

## Datasets

The project data files are stored in the [dataset folder](dataset/).

| Dataset | Description |
|---|---|
| [dataset_part_1.csv](dataset/dataset_part_1.csv) | Initial launch data used in the capstone workflow |
| [dataset_part_2.csv](dataset/dataset_part_2.csv) | Processed launch dataset used for EDA |
| [dataset_part_3.csv](dataset/dataset_part_3.csv) | Additional processed data for analysis |
| [Spacex.csv](dataset/Spacex.csv) | SpaceX launch records |
| [data_falcon9_cleaned.csv](dataset/data_falcon9_cleaned.csv) | Cleaned Falcon 9 dataset |
| [spacex_web_scraped.csv](dataset/spacex_web_scraped.csv) | Data collected through web scraping |
| [spacex_launch_geo.csv](dataset/spacex_launch_geo.csv) | Launch-site geographic data |

## Presentation and supporting material

- [Capstone presentation — PDF (47 slides)](presentation/SpaceX_Capstone_Presentation_47_Slides.pdf)
- [Capstone presentation — editable PowerPoint](presentation/SpaceX_Capstone_Presentation_47_Slides.pptx)
- [Plotly Dash lab guide](references/plotly_dash_lab_guide.pdf)

## Analysis workflow

1. Retrieve launch information from the SpaceX API.
2. Scrape historical launch records and prepare a structured dataset.
3. Clean, transform and engineer variables for analysis.
4. Explore launch-site, payload, orbit and temporal patterns with visualizations.
5. Use SQL queries to investigate launch records and landing outcomes.
6. Map launch sites and geographic context with Folium.
7. Develop an interactive Plotly Dash dashboard.
8. Train and evaluate classification models for first-stage landing prediction.

## Reproducibility and evidence status

The repository contains the notebooks, datasets and presentation artefacts. Notebook metadata currently indicates execution counts in several notebooks, but the committed notebook files do not contain saved cell outputs in the inspected versions; the web-scraping notebook also has no recorded executed cells. Therefore, the presence of a notebook or execution count alone should not be interpreted as proof that its results were successfully generated.

Before treating this project as a final, fully reproducible submission:

- Run each notebook from top to bottom in the documented environment and save the outputs.
- Verify API and scraping results against their source data.
- Preserve the executed SQL query outputs and result tables.
- Export the Folium map and include the actual proximity-analysis evidence.
- Run the Plotly Dash application and capture working dashboard screenshots.
- Record the train/test methodology, model comparison metrics and the best model's confusion matrix.
- Ensure all figures and claims in the presentation match the committed notebook outputs.

## Suggested environment

Python 3.10 or later is recommended. Install the libraries required by the notebooks:

```bash
pip install pandas numpy requests beautifulsoup4 lxml matplotlib seaborn scikit-learn sqlalchemy ipython-sql folium plotly dash
```

Some course notebooks may rely on Skills Network or Jupyter-specific setup. Follow the setup instructions included in each notebook.

## Data sources and attribution

Use and cite the source URLs documented in the notebooks, including the SpaceX API, historical launch-record source and IBM Skills Network course materials. Cite any additional datasets or external resources used.

## Academic integrity and security

Only report results that can be traced to the project's data and executed code. Clearly distinguish verified outputs, derived descriptive calculations and pending work. Do not commit API keys, passwords, access tokens, private credentials or personal data.
