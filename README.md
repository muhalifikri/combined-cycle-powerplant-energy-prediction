# Combined Cycle Power Plant Energy Output Prediction ⚡🏭

A regression-based Machine Learning project designed to predict the net hourly electrical energy output (MW) of a Combined Cycle Power Plant (CCPP) using ambient weather conditions and steam turbine exhaust vacuum data.

---

## 📌 Problem Background

Power plants are expected to deliver a reliable supply of electricity every hour, yet their output fluctuates as environmental conditions shift. In a **Combined Cycle Power Plant (CCPP)**—known in Indonesia as *PLTGU*—waste heat from a gas turbine is reused to generate steam that drives a steam turbine, improving overall efficiency.

However, operators cannot control the weather. Because a gas turbine draws in surrounding air, ambient temperature, pressure, and humidity directly influence electrical output, alongside *exhaust vacuum* conditions on the steam turbine side.

To replace rough guesswork in generation planning with measurable insights, this project develops an explainable regression model to answer three core questions:
1. **How strongly** does each environmental factor affect electrical output?
2. **Which factor** has the biggest impact?
3. **How accurately** can power output be predicted from these four factors alone?

## 📈 Project Output

The core deliverable of this project is a **Linear Regression Model** (serving as an interpretable baseline) capable of estimating the plant's net hourly electrical output in **MW**, along with clear insights into how each feature drives power generation.

* **Live Web App Demonstration:** `[Add Hugging Face Spaces / Streamlit URL here]`

## 📂 Repository Outline

* `[main_notebook_name].ipynb`: Core development notebook covering Exploratory Data Analysis (EDA), data preprocessing, Linear Regression modeling, and evaluation.
* `[inference_notebook_name].ipynb`: *(Optional)* Dedicated notebook simulating inference on new/unseen environmental data.
* `deployment/`: *(Optional)* Directory holding the application script (e.g., `app.py`), serialized model, and `requirements.txt` for web deployment.

## 📊 Dataset Overview

* **Source:** [UCI Machine Learning Repository - Combined Cycle Power Plant](https://archive.ics.uci.edu/dataset/294/combined+cycle+power+plant)
* **Dataset Size:** ~42,000 hourly average records from a power plant operating at full load.
* **Features & Target:**
  * `amb_temp`: Ambient temperature around the plant
  * `amb_pres`: Ambient air pressure
  * `rel_humi`: Relative humidity
  * `exh_vacuum`: Steam turbine exhaust vacuum
  * `energy_output` *(Target)*: Net electrical power generated (MW)

## 🧠 Methodology

This project starts with **Linear Regression** as a baseline model. Its simplicity makes it easy to communicate to stakeholders, and its coefficients let us read each factor's direction and magnitude directly before exploring more complex algorithms.

### Evaluation Metrics
Model performance is evaluated using standard regression metrics:
* **R² Score (Coefficient of Determination):** To measure how well the four features explain variance in electrical output.
* **MAE (Mean Absolute Error) & RMSE (Root Mean Squared Error):** To quantify average prediction error in MW.

*(Add final test scores here once your training is complete, e.g., R² = 0.xx, RMSE = x.xx MW.)*

## 🛠️ Tech Stack

* **Language & Core Libraries:** Python, NumPy, Pandas
* **Data Visualization:** Matplotlib, Seaborn
* **Machine Learning:** Scikit-Learn
* **Development & Deployment:** Jupyter Notebook / VS Code, Streamlit, Hugging Face Spaces

---

## 🔗 References & Project Artifacts

* **Original Dataset Source:** [UCI Combined Cycle Power Plant Dataset](https://archive.ics.uci.edu/dataset/294/combined+cycle+power+plant)
* **Interactive Web Application:** `[Add Hugging Face Spaces URL here]`
* **Saved Model Artifact:** `[Add Google Drive / GitHub link to .pkl file if applicable]`
