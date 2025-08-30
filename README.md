# Zomato Data Analysis Using Python

## Project Overview
This project analyzes Zomato restaurant data to uncover insights about ratings, pricing, online ordering, and dining preferences. Using Python, the notebook performs data cleaning, exploratory data analysis (EDA), and visualization to better understand restaurant trends.

---

## Files in This Repository
- **Zomato_Data_Analysis_Using_Python.ipynb** – Jupyter Notebook containing the complete analysis.
- **Zomato-data-.csv** – Raw dataset used for analysis.
- **README.md** – Project documentation.

---

## Dataset Schema
The dataset contains 148 rows and 7 columns:
- `name` – Restaurant name  
- `online_order` – Online ordering availability (Yes/No)  
- `book_table` – Table booking availability (Yes/No)  
- `rate` – Restaurant rating (e.g., 4.1/5)  
- `votes` – Number of user votes  
- `approx_cost(for two people)` – Approximate cost for two people  
- `listed_in(type)` – Type of restaurant (Buffet, Café, etc.)  

---

## Data Cleaning Steps
1. **Rate column cleanup:** Converted ratings like `4.1/5` into numeric values (e.g., `4.1`).  
2. **Handled missing or inconsistent values:** Verified `online_order` and `book_table` columns for consistency.  
3. **Standardized cost column:** Ensured `approx_cost(for two people)` is numeric for analysis.  
4. **Removed unnecessary spaces and duplicates.**  

---

## Analysis Performed
- **Exploratory Data Analysis (EDA):**
  - Distribution of restaurant ratings  
  - Relationship between online orders and ratings  
  - Impact of table booking availability on votes and ratings  
  - Cost trends vs. ratings  
  - Restaurant type popularity (Buffet, Café, etc.)  

- **Visualizations:**
  - Bar charts for categorical data (online_order, book_table, listed_in(type))  
  - Histograms for ratings and cost distributions  
  - Scatter plots to examine cost vs. rating relationships  
  - Heatmaps to check correlations  

---

## Key Insights
- Restaurants offering **online ordering** generally have more user votes.  
- **Buffet** restaurants dominate certain cost ranges.  
- **Higher-rated restaurants** do not always mean higher cost.  
- **Table booking availability** shows a slight positive influence on ratings.  

---

## Tools & Libraries Used
- **Python 3**  
- **Pandas** – Data manipulation  
- **NumPy** – Numerical computations  
- **Matplotlib & Seaborn** – Data visualization  
- **Jupyter Notebook** – Interactive environment  

---

## How to Run
1. Clone this repository:  
   ```bash
   git clone https://github.com/your-username/zomato-data-analysis.git

## Contact

- **Author** : Chanchal Mahor
- **Email** : chanchal01232@gmail.com
- **Linkdin** : linkedin.com/in/chanchalmahor