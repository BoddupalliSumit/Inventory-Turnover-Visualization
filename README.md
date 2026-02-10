# Inventory-Turnover-Visualization
# Overview

This project analyzes and visualizes the Inventory Turnover Ratio to help operations teams plan restocking efficiently.

The turnover ratio is calculated using:

Turnover Ratio = Cost of Goods Sold (COGS) / Average Inventory

The project includes analysis in both Excel and Python.

# Files Included

inventory_turnover_5years.xlsx – Excel dataset and interactive chart

turnover_analysis.py – Python script for analysis

turnover_12months.png – Line chart of last 12 months turnover

# Excel Work

The Excel file contains:

Monthly inventory and sales data

Turnover ratio calculation

Pivot table

Interactive line chart with slicers

You can use slicers to filter by year or month and view turnover trends dynamically.

# Python Work

The Python script:

Loads the Excel file using pandas

Selects the last 12 months of data

Plots turnover ratio using matplotlib

Saves the chart as a PNG file

How to Run

Install required libraries:

pip install pandas matplotlib openpyxl


Run the script:

python turnover_analysis.py


The output image will be saved as:

turnover_12months.png

# Purpose

This project helps:

Identify fast and slow-moving inventory

Understand seasonal trends

Support better restocking decisions
