# Demos

Repository containing assets used in demos.

## Repository structure

| Folder | Content |
|---|---|
| [`spatial`](spatial) | Assets for Oracle Spatial demos and workshops. |
| [`spatial/spatial-ai`](spatial/spatial-ai) | Assets for the LiveLabs workshop *Make Better Predictions with Spatial ML Algorithms on Oracle Autonomous AI Database Serverless*. The workshop uses OML4Py Spatial AI to predict electric vehicle (EV) adoption in California. |
| [`spatial/spatial-ai/notebooks`](spatial/spatial-ai/notebooks) | Notebooks for the Spatial AI workshop, plus a `.gitignore` for temporary, OS, and editor files. |
| [`spatial/spatial-ai/notebooks/oml4py`](spatial/spatial-ai/notebooks/oml4py) | Oracle Machine Learning for Python (OML4Py) notebooks, grouped by the type of spatial data they use. |
| [`spatial/spatial-ai/notebooks/oml4py/vector`](spatial/spatial-ai/notebooks/oml4py/vector) | OML notebooks (`.dsnb`) that work with spatial vector data (points and polygons, such as zip code areas and EV charging station locations). They cover Labs 2-5 of the workshop. To use them, import them into OML Notebooks on Autonomous AI Database Serverless. The folder also contains `oml-notebooks.zip`, the archive of these notebooks that the workshop downloads. |

### Notebooks in `spatial/spatial-ai/notebooks/oml4py/vector`

| Notebook | Description |
|---|---|
| Lab 2 - Load and explore data | Loads spatial and non-spatial data from OCI Object Storage into Autonomous AI Database tables and explores it. |
| Lab 3 - Prepare data | Merges the EV and demographic data with zip code geometries, fills data gaps with a spatial algorithm, and engineers a spatial feature. |
| Lab 4 - Create predictive models | Builds spatial and non-spatial regression models for EV adoption and compares their results. |
| Lab 5 - Cleanup | Removes the database objects created during the workshop. |

## Building the workshop download

The workshop downloads these notebooks as `oml-notebooks.zip` directly from this repository on GitHub. After you change a notebook, rebuild `spatial/spatial-ai/notebooks/oml4py/vector/oml-notebooks.zip` from the `.dsnb` files and commit it together with the notebook changes.
