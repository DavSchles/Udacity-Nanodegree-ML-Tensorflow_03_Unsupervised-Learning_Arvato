# Arvato Bertelsmann: Customer Segmentation & Acquisition Project

## 📌 Project Overview
This project is part of the Udacity Data Science Nanodegree in collaboration with Arvato Financial Solutions. The goal is to analyze demographics data for the general population of Germany and compare it against the customer base of a mail-order company.

* **Dataset Size**: 890k+ rows | 85 columns
* **Goal**: By applying unsupervised learning techniques, identify potential customer segments and predict which individuals are most likely to respond to a marketing campaign.

## 🛠 Tech Stack
*   **🐍 Language**: Python 3.9
*   **📊 Data Manipulation**: `Pandas 1.5.3`, `NumPy 1.26.4`
*   **📈 Visualization**: `Matplotlib 3.9.2`
*   **📓 Environment**: Anaconda / Jupyter Notebook
*   **🤖 ML Library**: `Scikit-Learn 1.5.1`

## 📁 Project Structure
*   **`data/raw/`**: Original dataset.
*   **`notebooks/`**: Main analysis and model development (`Identify_Customer_Segments.ipynb`).
*   **`environment.yml` / `requirements.txt`**: Dependency files for environment setup.

## 📊 Data Description
The analysis is based on four main datasets provided by Arvato:
1.  **General Population:** Demographics of the German population.
2.  **Customers:** Demographics of the company’s existing customers.
4.  **Metadata:** Attribute explanations (e.g., `LP_Status_Grob` for social status aggregation).

## 📝 Summary of Findings

*   15 Clusters identified in the national (large) dataset (using Elbow method)
*   When compared to the national dataset, some clusters extracted from the customers dataset are over- or underrepresented, which allows to refine or exclude these profiles from the marketing campaigns.
*   Cluster overrepresented by more than 20% --> high income, climate awareness, and no child while less money saving and no house property.
*   Cluster underrepresented by more than 10% --> rational, money-saving, low-income, dreamful and young.


## 🚀 Setup & Installation

### Option 1: Using Conda (Recommended)
```bash
conda env create -f environment.yml
conda activate udacity_ml-tf_unsupervized
````

### Option 2: Using Pip
````bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
````