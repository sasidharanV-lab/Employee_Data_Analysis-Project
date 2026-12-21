Employee Data Analysis Project
---------------------
1. Project Title
---------------------
Employee Data Analysis using Python
------------------------------------
2. Project Description
------------------------------------
The Employee Data Analysis project is a Python-based data analysis project used to understand employee information and identify useful business insights.

The main objective of this project is to perform data cleaning, exploratory data analysis (EDA), and data visualisation using Python libraries.

This project analyses employee details such as salary, age, department, city, gender, and joining date.

It also uses different charts to understand employee salary distribution, age distribution, and yearly employee joining trends.
-------------------------
3. Libraries Used
------------------------
The following Python libraries are used in this project:

Library	Purpose
Pandas	Data cleaning and data analysis
NumPy	Numerical calculations
Matplotlib	Creating charts and graphs
Seaborn	Statistical data visualisation
OS	Creating folders and managing files
-----------------------
4. Dataset Details
-----------------------
Dataset Name: employee.csv

Total Records: 8 employees

Total Columns: 8

The dataset contains the following columns:

Column Name	Description
id	Unique employee ID
name	Employee name
department	Employee department
salary	Employee salary
city	Employee city
age	Employee age
gender	Employee gender
joiningDate	Employee joining date

Departments: Sales, HR, IT, Finance

Cities: Chennai, Bangalore, Mumbai
=================================
5. How to Install Libraries
==================================
Step 1: Install Python

Download and install Python from:

https://www.python.org/

Step 2: Open VS Code Terminal

Open your project folder in VS Code and open the integrated terminal.

Step 3: Install Required Libraries

Run the following command:

bash
pip install pandas numpy matplotlib seaborn jupyter

Step 4: Verify Installation
python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

print("Libraries imported successfully")
============================
6. How to Run the Notebook
============================
Follow these steps to run the project:

Download or clone the project from GitHub.
Open the project folder in VS Code.
Install the required Python libraries.
Open employee_analysis.ipynb.
Select the Python interpreter.
Select the Jupyter kernel.
Run each code cell using Shift + Enter.
Check the output below each cell.
Run using Terminal


Open employee_analysis.ipynb and execute the notebook cells.
------------------------
7. Project Results
------------------------
The project performs the following analysis:

Data Cleaning
Checked and handled missing values.
Checked and removed duplicate records.
Standardised text columns.
Converted the joiningDate column into datetime format.
Checked numerical data for outliers.
Exploratory Data Analysis
Calculated mean, median, minimum, maximum, and standard deviation of employee salaries and ages.
Compared average salaries across departments.
Analysed employee distribution by city and gender.
Studied relationships between numerical columns.
Identified useful employee-related business insights.
Data Visualisations

Created five charts using Matplotlib and Seaborn:

Bar Chart – Average Salary by Department.
Histogram – Employee Age Distribution.
Scatter Plot – Employee Age vs Salary.
Line Chart – Yearly Employee Joining Trend.
Box Plot – Employee Salary Distribution.
Key Findings
Finance department has the highest average salary of ₹90,000.
Sales department has the lowest average salary of ₹41,000.
The average employee age is 29.25 years.
Chennai has the highest number of employees.
Four different joining years are represented, with two employees joining in each year.
Conclusion

This project helped me understand how to use Python for data cleaning, exploratory data analysis, and data visualisation.

By using Pandas, NumPy, Matplotlib, and Seaborn, I analysed employee information and created meaningful visualisations.

The project improved my understanding of Python programming and basic data engineering concepts.

Project Status: Completed

Tools: Python, VS Code, Jupyter Notebook, Git, and GitHub.

---------------------------------
my project folder structure
-------------------------------
Employee_Data_Analysis/
│
├── employee.csv
├── clean_data.csv
├── employee_analysis.ipynb
├── README.md
├── requirements.txt
│
└── reports/
    └── figures/
        ├── bar_chart.png
        ├── histogram.png
        ├── scatter_plot.png
        ├── line_chart.png
        └── box_plot.png