# Exploratory Data Analysis Projects

Six notebooks that clean, explore and visualize real-world style datasets with pandas, Matplotlib and Seaborn.

| Notebook | Question | Data |
|---|---|---|
| [lifeexpectancyEDA.ipynb](lifeexpectancyEDA.ipynb) | What goes along with longer life expectancy? | 2,938 country-year rows, included |
| [Playstore2real2.ipynb](Playstore2real2.ipynb) | Which app categories dominate Google Play? | 10,841 apps, included |
| [Student_Performance_EDA.ipynb](Student_Performance_EDA.ipynb) | How do background factors relate to exam scores? | 1,000 students, [Kaggle](https://www.kaggle.com/datasets/spscientist/students-performance-in-exams) |
| [Red_Wine_EDAcleaned_py.ipynb](Red_Wine_EDAcleaned_py.ipynb) | What relates to wine quality? | 1,599 red wines, not included |
| [BharatpurhospitalEDA.ipynb](BharatpurhospitalEDA.ipynb) | How do chronic conditions relate to visits, cost and quality of life? | 50 patient records, not included |
| [stock_analysis.ipynb](stock_analysis.ipynb) | How did Tesla stock move from 2010 to 2020? | 2,416 trading days, see [stock_analysis](https://github.com/sujan7787/stock_analysis) |

## Some findings

- **Google Play:** Family (about 19%) and Game are the largest categories.
- **Red wine:** of the measured properties, alcohol has a clear positive correlation with quality (0.48).
- **Hospital data:** patients with two chronic conditions had a higher average treatment cost and a lower quality-of-life score than patients with none. With only 50 records, this is a pattern to explore, not proof.

## Run

```bash
pip install jupyter pandas numpy matplotlib seaborn openpyxl
jupyter notebook
```

## Author

Sujan Aryal · [GitHub](https://github.com/sujan7787)
