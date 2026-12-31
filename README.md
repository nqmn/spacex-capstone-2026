# SpaceX Falcon 9 First-Stage Landing Prediction

**Author:** Mohd Adil Mokti  
**Course:** IBM Applied Data Science Capstone  
**Project status:** Working repository package — evidence and execution validation still in progress.

## Project objective

Explore historical Falcon 9 launch records and develop an evidence-based analysis of factors associated with first-stage landing outcomes. The capstone workflow covers data collection, web scraping, data wrangling, exploratory data analysis (EDA), SQL, geographic analysis with Folium, interactive analysis with Plotly Dash, and classification modelling.

## Repository structure

```text
.
├── notebooks/
│   ├── 01_spacex_api_data_collection.ipynb
│   ├── 02_spacex_web_scraping.ipynb
│   ├── 03_spacex_data_wrangling.ipynb
│   ├── 04_spacex_eda_visualization.ipynb
│   ├── 05_spacex_eda_sql.ipynb
│   ├── 06_spacex_folium_launch_site_map.ipynb
│   └── 07_spacex_machine_learning_prediction.ipynb
├── presentation/
│   ├── SpaceX_Capstone_Presentation_47_Slides.pptx
│   └── SpaceX_Capstone_Presentation_47_Slides.pdf
└── references/
    └── plotly_dash_lab_guide.pdf
```

## Workflow

1. Collect launch records using the SpaceX API.
2. Scrape historical launch records from the course's designated source.
3. Clean, transform, and engineer variables for analysis.
4. Explore launch-site, orbit, payload, and yearly patterns.
5. Run SQL queries to answer the capstone questions.
6. Visualize launch-site geography and proximity using Folium.
7. Build an interactive Plotly Dash dashboard.
8. Train and evaluate classification models for landing outcome prediction.
9. Present findings with traceable evidence and reproducible outputs.

## Reproducibility and evidence status

The notebook files in this initial package are the supplied course exercise notebooks. At packaging time, their saved execution outputs were not populated. Therefore, this repository does **not** claim that all analyses have been executed or independently validated.

The updated presentation contains descriptive EDA charts recalculated from the IBM DS0321 course dataset (`dataset_part_2.csv`, 90 Falcon 9 records from 2010 through 2020). These aggregate charts are not a substitute for preserving the learner's executed notebook outputs.

Before final submission:
- Execute notebooks in order and save outputs.
- Include SQL query results and database/schema details.
- Export Folium map HTML and screenshots, including measured proximity outputs.
- Run the Plotly Dash app and capture actual dashboard screenshots.
- Record model evaluation metrics, test split, model comparison, and confusion matrix.
- Add the actual GitHub repository URL to the presentation and report.
- Verify every claim and figure against notebook outputs.

## Suggested environment

Python 3.10+ is recommended. Install only the packages required by the notebooks:

```bash
pip install pandas numpy requests beautifulsoup4 lxml   matplotlib seaborn scikit-learn sqlalchemy ipython-sql   folium plotly dash
```

Some course notebooks may depend on Skills Network/JupyterLite-specific setup or SQL magic extensions. Follow the setup instructions embedded in each notebook.

## Data and attribution

Use the dataset and source URLs specified in the course notebooks. Cite SpaceX API documentation, the historical launch-record source, IBM Skills Network course materials, and any additional data source used. Do not commit API credentials, passwords, access tokens, personal data, or other secrets.

## Academic integrity

Report only results generated from the submitted project data and code. Distinguish verified results, derived calculations, and pending work. Do not present example values, external repository outputs, or unexecuted notebook code as learner-generated experimental results.
