# 📝 GLAB 386.3.9 — Adding New Columns to a DataFrame

In this lab, we enhance the existing `df_cars` DataFrame by adding two new columns:

---

## 🔍 Exploratory Data Analysis (EDA) — First Look
Before adding new columns, we review the dataset structure:

- **Shape** (rows × columns)
- **Missing values**
- **Duplicates**
- **Unique values**
- **Data types**
- **Central tendency** (mean, median)
- **Dispersion** (std, min, max)

### Profiling Techniques
- Data type validation  
- Statistical summaries  
- Value counts  
- Uniqueness & cardinality  
- Pattern recognition  
- Cross‑validation  

---

## 🆕 New Columns Created

### 1️⃣ MPG_Category  
Categorizes each car based on fuel efficiency:
- Low (< 20 MPG)
- Medium (20–29 MPG)
- High (≥ 30 MPG)

Created using `.apply()` with a custom function.

### 2️⃣ Weight_kg  
Converts weight from pounds to kilograms using:

