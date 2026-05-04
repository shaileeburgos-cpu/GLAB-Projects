📘 GLAB 386.3.2 — Creating Pandas DataFrames
📌 Overview
This lab focuses on creating pandas DataFrames using three different methods:

From lists

From a dictionary

From a NumPy array

You also practice inspecting DataFrame structure, accessing columns, and performing basic exploratory data analysis (EDA). This lab builds foundational skills you’ll use in all future data‑analysis work.

🧠 Learning Objectives
Create DataFrames using multiple input formats

Understand DataFrame structure (rows, columns, dtypes)

Access columns using bracket notation

Use .head(), .info(), .describe() for EDA

Strengthen notebook organization using Markdown + code cells

🗂 Project Structure
Code
GLAB-386.3.2/
│
├── creating_pd_df.ipynb     # Jupyter Notebook with all steps
└── README.md                # This documentation
🧩 Methods Demonstrated
1️⃣ Creating a DataFrame from Lists
python
import pandas as pd

cars = ["Chevrolet Vega", "Ford Pinto", "Toyota Corolla"]
mpg = [21, 18, 32]

df_list = pd.DataFrame({
    "Car": cars,
    "MPG": mpg
})
df_list
2️⃣ Creating a DataFrame from a Dictionary
python
data = {
    "Car": ["Chevrolet Vega", "Ford Pinto", "Toyota Corolla"],
    "MPG": [21, 18, 32],
    "Cylinders": [4, 4, 4]
}

df_dict = pd.DataFrame(data)
df_dict
3️⃣ Creating a DataFrame from a NumPy Array
python
import numpy as np

arr = np.array([
    ["Chevrolet Vega", 21, 4],
    ["Ford Pinto", 18, 4],
    ["Toyota Corolla", 32, 4]
])

df_array = pd.DataFrame(arr, columns=["Car", "MPG", "Cylinders"])
df_array
🔍 EDA Techniques Used
Your notebook should demonstrate:

df.head() — preview rows

df.info() — data types + memory

df.describe() — numeric summary

df.columns — column names

df["Car"] — access a single column

df[["Car", "MPG"]] — access multiple columns

These match the examples shown in your screenshot.

📝 Notes from the Lab (based on your screenshot)
You accessed column names using df_cars.columns[0]

You selected multiple columns using df_cars.columns[[0, 1, 9]]

You viewed a full column using df_cars["Car"]

You explored the dataset using .head()

These are all correct and expected steps for this GLAB.

▶️ Running the Notebook
Open creating_pd_df.ipynb in VS Code

Select your environment kernel (e.g., pandasEnv)

Run each cell in order

👤 Author
Danielle Burgos 
Per Scholas — Data Analytics Program
Lab: GLAB 386.3.2