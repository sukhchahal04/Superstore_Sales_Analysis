# Superstore Sales Analysis

Exploratory data analysis of the Sample Superstore dataset in Python, looking at customers, shipping, geography, products and sales trends for US orders from 2014 to 2017.

## Dataset

`Sample - Superstore.csv` has 9,994 rows and 21 columns, with no missing values. Each row is one line item, so a single order can span several rows. The columns cover order and shipping details, customer segment, location, product category, sales, quantity, discount and profit.

## What the notebook covers

- **Customers:** segment distribution, sales by segment, most frequent and highest-spending customers
- **Shipping:** usage of each ship mode
- **Geography:** activity by city and state, sales by state (including a choropleth map)
- **Products:** categories and sub-categories, top sub-categories by sales (including a sunburst chart)
- **Trends:** yearly and quarterly sales

## Key findings

- Total sales are about $2.30M.
- The Consumer segment contributes the most sales ($1.16M, about 51%), followed by Corporate ($706K) and Home Office ($430K).
- California ($458K), New York ($311K) and Texas ($170K) lead in sales.
- Phones ($330K) and Chairs ($328K) are the top sub-categories.
- Sales dipped about 3% in 2015, then grew in 2016 and 2017, reaching $733K.
- Q4 was the strongest quarter in every year.
- Standard Class is the most used ship mode (about 60% of line items).

## Tech stack

Python, pandas, NumPy, Matplotlib, Plotly, us, Jupyter Notebook

## Project structure

```
├── Analysis.ipynb
├── Dataset/
│   └── Sample - Superstore.csv
└── README.md
```

## Getting started

1. Clone the repository and open its folder.
2. Install the dependencies:

   ```bash
   pip install numpy pandas matplotlib plotly us nbformat jupyter
   ```

3. Start Jupyter, open the notebook and run all cells:

   ```bash
   jupyter notebook Analysis.ipynb
   ```

The interactive Plotly charts may not appear in GitHub's notebook preview. Run the notebook locally to see them.

## Author

Sukhsirjan
