# SpaceX Falcon 9 First Stage Landing Prediction

Applied Data Science Capstone (IBM Data Science Professional Certificate).
Goal: predict whether the Falcon 9 first stage will land successfully, since a reused first stage lowers the cost of a launch.

## Contents

| Folder / file | Description |
|---|---|
| `notebooks/1_data_collection_api.ipynb` | Collect launch data from the SpaceX REST API and clean it |
| `notebooks/2_web_scraping.ipynb` | Scrape Falcon 9 launch records from Wikipedia with BeautifulSoup |
| `notebooks/3_data_wrangling.ipynb` | Explore the data and create the landing `Class` label |
| `notebooks/4_eda_sql.ipynb` | Exploratory analysis with SQL (SQLite) |
| `notebooks/5_eda_data_visualization.ipynb` | Exploratory analysis with seaborn / matplotlib |
| `notebooks/6_folium_launch_site_location.ipynb` | Interactive launch site map with Folium |
| `notebooks/7_machine_learning_prediction.ipynb` | Logistic Regression, SVM, Decision Tree and KNN with GridSearchCV |
| `dashboard/spacex-dash-app.py` | Plotly Dash dashboard (site dropdown, success pie chart, payload slider, scatter plot) |
| `dashboard/spacex_launch_dash.csv` | Dataset used by the dashboard |
| `screenshots/` | Output screenshots from the labs |

Run the dashboard with `pip install pandas dash` then `python spacex-dash-app.py` (open http://127.0.0.1:8050).

## Key results

- 90 Falcon 9 launches in the wrangled data; 60 landed successfully (success rate 0.667).
- Launches per site: CCAFS SLC 40 = 55, KSC LC 39A = 22, VAFB SLC 4E = 13.
- Dashboard: KSC LC-39A has the most successful launches and the highest success rate (76.9%).
- Models on the 18-sample test set: Logistic Regression 0.8333, SVM 0.8333, KNN 0.8333, Decision Tree 0.7222.
  Three models tie on test accuracy.

## Note

The web scraping notebook requests a fixed Wikipedia snapshot. Wikipedia rate-limited the lab environment (HTTP 429) during the run, so the later labs use the course-provided datasets.
