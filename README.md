# DSA2040A OLAP Assignment

This repository contains my OLAP (Online Analytical Processing) assignment for the DSA2040A course.

## Overview

The project demonstrates the use of OLAP concepts using Python, SQLite, and pandas. It includes:

- Creation of an in-memory SQLite database with tables for products, sales, and dates.
- Insertion of sample sales data covering multiple products, categories, and dates.
- Execution of ROLAP queries using SQL for aggregations such as average revenue by category and total sales by year.
- Construction of MOLAP-style data cubes using pandas pivot tables.
- Demonstration of HOLAP by combining detailed sales data with aggregated summaries.
- Implementation of OLAP operations including Slice, Dice, Roll-Up, and Drill-Down.
- Visualization of results using seaborn and matplotlib, such as bar charts and heatmaps.

## Files

- olap_assignment.ipynb: Jupyter Notebook containing the full implementation and analysis.
- README.md: This documentation file.

## How to Run

1. Ensure Python 3.8+ is installed.
2. Install required libraries using:
pip install pandas numpy matplotlib seaborn                                                                                                                                                                                                         3. Open the Jupyter Notebook olap_assignment.ipynb.
4. Run the cells sequentially to see the data setup, queries, OLAP operations, and visualizations.

## Notes

- The database is created in-memory and data is loaded fresh every time the notebook runs.
- Visualizations provide insights into sales revenue across different product categories and time periods.

Feel free to explore and modify the notebook for further analysis or extensions.
