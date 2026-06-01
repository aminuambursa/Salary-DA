# Salary Data Analysis 💼📊

A comprehensive exploratory data analysis (EDA) project on a real-world salary dataset sourced from Indian job markets. The analysis uncovers compensation trends across job roles, cities, company ratings, and employment types using Python.

---

## 📂 Dataset Overview

| Feature | Details |
|---|---|
| **Records** | 22,770 salary entries |
| **Columns** | 8 (Rating, Company Name, Job Title, Salary, Salaries Reported, Location, Employment Status, Job Roles) |
| **Locations** | 10 Indian cities (Bangalore, Mumbai, Delhi, Pune, Hyderabad, etc.) |
| **Job Roles** | 11 categories (SDE, Android, Frontend, Java, IOS, Testing, Backend, Web, Python, Database, Mobile) |
| **Employment Types** | Full Time, Intern, Contractor, Trainee |

---

## 🧠 Business Questions Answered

1. What does the salary distribution look like?
2. Which job roles have the highest average salary?
3. Which cities offer the highest average salary?
4. Which companies in New Delhi with a rating of 5 pay the highest and lowest?
5. Which job title has the highest number of salaries reported?
6. Which 10 companies provide the highest average salary (min. 20 reports)?
7. Is there a relationship between company rating and salary?
8. Does employment status affect salary?
9. Which job roles are most common?

---

## 🔑 Key Findings

### 💰 Salary Distribution
- Right-skewed distribution; median salary ~₹500,000
- Outliers removed using IQR method (22,770 → 21,014 records)

### 🏆 Top Paying Job Roles (Average Salary)
| Rank | Job Role | Avg. Salary (₹) |
|---|---|---|
| 1 | Database | 702,554 |
| 2 | SDE | 648,182 |
| 3 | IOS | 593,214 |
| 4 | Mobile | 589,857 |
| 5 | Backend | 529,104 |

### 🌆 Top Paying Cities (Average Salary)
| Rank | City | Avg. Salary (₹) |
|---|---|---|
| 1 | Mumbai | 702,195 |
| 2 | Bangalore | 568,223 |
| 3 | Jaipur | 566,153 |
| 4 | Pune | 562,387 |
| 5 | New Delhi | 542,717 |

### 🏢 Top Companies (Min. 20 Salary Reports)
| Company | Avg. Salary (₹) |
|---|---|
| Expedia Group | 1,350,000 |
| Nokia | 1,200,000 |
| Amadeus | 1,200,000 |
| Ola | 1,000,000 |
| Alcatel-Lucent | 1,000,000 |

### 📊 Employment Status vs. Salary
| Status | Avg. Salary (₹) |
|---|---|
| Full Time | 579,305 |
| Contractor | 501,507 |
| Intern | 338,353 |
| Trainee | 324,303 |

### 📈 Company Rating vs. Salary
- Correlation: **0.025** — near-zero relationship
- Higher ratings do **not** significantly predict higher salaries

### 🔢 Most Common Job Roles
- SDE dominates with **7,245 records**
- Followed by Android (2,812) and Frontend (2,034)

---

## 🛠️ Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/aminuambursa/Salary-DA.git
   cd Salary-DA
   ```

2. **Install dependencies**
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

3. **Launch Jupyter Notebook**
   ```bash
   jupyter notebook "Project+14+-+Salary+Data+Analysis.ipynb"
   ```

---

## 📈 Usage

Open the notebook and run all cells sequentially. Each section is labeled:

1. **Import Libraries** — pandas, numpy, matplotlib, seaborn
2. **Load Dataset** — update the CSV path to your local directory
3. **Basic Dataset Understanding** — shape, dtypes, summary stats
4. **Data Cleaning** — null check, duplicate removal
5. **Outlier Detection** — IQR-based salary filtering
6. **Univariate Analysis** — salary distribution histogram
7. **Business Questions** — 9 analytical questions with visualizations
8. **Mini Dashboard** — 4-panel summary chart

---

## 🔬 Methodology

### Data Cleaning
- No missing values found across all 8 columns
- Removed duplicate rows (no change in count)
- Removed salary outliers using **IQR method** (Q1 - 1.5×IQR to Q3 + 1.5×IQR)

### Analysis Techniques
- **Groupby aggregation** — mean salary by role, city, company
- **Correlation analysis** — Pearson correlation between rating and salary
- **Filtering** — conditional queries (e.g., rating = 5, location = New Delhi)
- **Frequency analysis** — value_counts for roles and job titles

### Visualizations
- Histogram with KDE (salary distribution)
- Bar charts (job roles, cities)
- Box plots (employment status)
- Scatter plot + regression line (rating vs salary)
- Line plot (salary trend by rating)
- Horizontal bar chart (job role frequency)
- 4-panel mini dashboard

---

## 📚 Dependencies

```
pandas
numpy
matplotlib
seaborn
jupyter
```

---

## 📊 Mini Dashboard Preview

The notebook includes a 4-panel summary dashboard:
- Salary Distribution
- Rating vs Salary (scatter + trendline)
- Average Salary by Rating (line)
- Top Locations by Average Salary (horizontal bar)

---

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome. Feel free to open an issue or submit a pull request.

## 📄 License

Open for educational and portfolio purposes. Please credit appropriately if reused.

## 📧 Contact

**Aminu Musa Ambursa**

For questions or collaboration, open an issue or reach out via GitHub.

---

*Part of the 15 Python Data Science Real World Hands-on Projects series.*
