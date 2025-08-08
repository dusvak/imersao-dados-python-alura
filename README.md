# Imersão de Dados com Python – Alura

This repository was created during the Alura Data Immersion with Python, a 4-day hands-on event focused on exploring, cleaning, visualizing, and deploying data analysis solutions.
The final deliverable is an interactive dashboard built with Streamlit, capable of filtering and visualizing salary data from data professionals worldwide between 2020 and 2025.

This project demonstrates skills in data analysis, data cleaning, interactive visualization, and web application deployment.

## Skills & Technologies

*   Python – data analysis & scripting
*   Pandas – data manipulation & cleaning
*   Seaborn / Matplotlib – static visualizations
*   Plotly Express – interactive visualizations
*   Streamlit – dashboard development & deployment
*   Jupyter Notebook – exploration & experimentation
*   Git & GitHub – version control

## Features
*   **Sidebar filters:** Year, Seniority, Contract Type, and Company Size
*   **Dynamic filtering:** All visualizations and metrics update instantly
*   **Key metrics:**
- Average Salary
- Maximum Salary
- Number of Records
- Most Frequent Job Title

*   **Interactive visualizations:**

- Top 10 jobs by average salary (bar chart)
- Annual salary distribution (histogram)
- Job type proportion (pie chart)
- Average Data Scientist salary by country (choropleth map)
- Filtered Data Table: View the underlying data based on applied filters

## Live Demo

*   You can access this project and test the data filters here: https://dusvak-imersao-dados-python-alura-2025.streamlit.app/


## Project Structure

```
imersao-dados-python-alura/
├── data
│   ├── salaries.csv               # Original dataset from Kaggle
│   ├── dados-imersao-final.csv     # Cleaned & translated dataset used in the dashboard
├── Imersao de Dados com Python - Alura.ipynb   # Data exploration, cleaning & visualization
├── app.py                          # Streamlit dashboard
├── requirements.txt                # Dependencies
├── .gitignore
└── README.md
```