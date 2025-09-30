# COVID19-Data-Analysis
A comprehensive COVID-19 data analysis project featuring global trends, top affected countries, risk heatmaps, and short-term case forecasting.

This project analyzes global COVID-19 data to provide insights into the pandemic’s trends and impact. It includes visualizations, risk assessment, and short-term forecasting to make the data understandable and actionable.

What You’ll Find in This Project
	•	Daily Trends: Track confirmed, recovered, and death cases for individual countries.
	•	Top 5 Countries: See which countries are most affected with easy-to-read bar charts.
	•	Global Risk Heatmap: An interactive world map showing relative risk based on active cases.
	•	7-Day Forecast: Short-term predictions for confirmed cases in the top affected countries.

Data Source

Data comes from the Johns Hopkins University CSSE COVID-19 Dataset, which is publicly available and updated regularly.

Repository Structure

COVID19-Data-Analysis/
├─ data/ – Raw CSV files: confirmed, deaths, recovered
├─ notebooks/ – Jupyter notebook with all analysis
├─ outputs/ – Charts and interactive maps
├─ README.md – This file
└─ requirements.txt – Python dependencies

How to Use
	1.	Clone the repository: git clone <your-repo-url>
	2.	Install dependencies: pip install -r requirements.txt
	3.	Open the notebook: notebooks/covid_analysis.ipynb
	4.	Follow the sections to:
	•	Load and clean the data
	•	Calculate daily and rolling metrics
	•	Visualize country trends and top affected countries
	•	Generate the global risk heatmap
	•	Forecast the next 7 days for top countries

Outputs
	•	top5_countries.png – Bar chart of the top 5 countries by confirmed cases
	•	risk_heatmap.html – Interactive world map showing COVID-19 risk

License

MIT License – Free to use and modify
