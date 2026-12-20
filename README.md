# Going Off the Rails: US Railroad Accident Analysis

Data analysis course final project (2023).
Team: Oz Nissenboim, Yuval Lebel, Uri Iron, Roy Binyamini.

Goal: understand when, where and why railroad accidents in the US happen, as a first step toward reducing how often they happen. Data: [Railroad Accident & Incident Data, Kaggle](https://www.kaggle.com/datasets/chrico03/railroad-accident-and-incident-data).

## What we did

- **Cleaning:** removed duplicate reports, checked numeric fields for impossible values with box plots, and filled missing values in test and maintenance fields.
- **Accident types:** compared how often each type happens against the injuries and deaths it causes.
- **Season and weather:** checked whether fatal accidents cluster in particular seasons or weather conditions.
- **Drugs and alcohol:** looked at accidents where an employee tested positive (about 20% of those were in Texas).
- **Location:** mapped accidents with GeoPandas and Folium and zoomed in on the locations with the most repeat accidents.

## Some findings

- Accidents with 3+ deaths were more common in summer, even though average train speed in summer was the lowest. Most of these involved a private car at a crossing, and driver inattention was the most common cause.
- Accidents where an employee was under the influence almost never had passengers on board.

## Files

- `9_trainProject2.1.ipynb` – the full analysis

## Stack

Python, Pandas, Seaborn, Matplotlib, GeoPandas, Folium
