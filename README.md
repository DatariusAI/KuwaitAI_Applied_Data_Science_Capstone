# 🚀 SpaceX Falcon 9 First Stage Landing Prediction

<div align="center">

![SpaceX](https://img.shields.io/badge/SpaceX-Falcon%209-black?style=for-the-badge&logo=spacex)
![Python](https://img.shields.io/badge/Python-3.11-blue?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Machine Learning](https://img.shields.io/badge/ML-Classification-orange?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Complete-success?style=for-the-badge)

**IBM Data Science Professional Certificate - Capstone Project**

*Predicting Rocket Landing Success Through Advanced Data Science & Machine Learning*

[View Notebooks](#-project-notebooks) · [Dashboard](#-interactive-dashboard) · [Results](#-key-findings)

---

</div>

## 📖 Table of Contents

- [About](#-about-this-project)
- [Business Problem](#-business-problem)
- [Repository Structure](#-repository-structure)
- [Project Workflow](#-complete-project-workflow)
- [Key Findings](#-key-findings--insights)
- [Technologies](#-technologies-used)
- [Installation](#-installation--setup)
- [Results](#-model-performance)
- [Author](#-author)

---

## 🎯 About This Project

This repository contains the **complete capstone project** for the IBM Data Science Professional Certificate. It demonstrates an end-to-end data science workflow, from data collection through machine learning model deployment, addressing a real-world business problem in the commercial space industry.

### Project Objective

**Can we predict if SpaceX Falcon 9 first stage will land successfully?**

This prediction enables competing companies to bid competitively against SpaceX for rocket launches by accurately estimating launch costs.

### Why This Matters

| Provider | Cost per Launch | Key Advantage |
|----------|----------------|---------------|
| **SpaceX Falcon 9** | $62 Million | Reusable first stage |
| **Other Providers** | $165+ Million | Expendable rockets |

**The Challenge:** Predicting landing success = Accurate cost estimation = Competitive advantage

---

## 💼 Business Problem

### The Space Industry Context

SpaceX disrupted the aerospace industry by developing reusable rocket technology, dramatically reducing launch costs. Understanding their success rate is crucial for competitors.

### Research Questions

🔍 What factors influence landing success?  
🔍 How does payload mass affect landing probability?  
🔍 Which launch sites have the best success rates?  
🔍 Does booster reuse improve outcomes?  
🔍 Can we build reliable predictive models?

---

## 📂 Repository Structure

### 📊 Project Notebooks

| Notebook | Description | Key Techniques |
|----------|-------------|----------------|
| `jupyter-labs-spacex-data-collection-api_solved.ipynb` | Data collection via SpaceX REST API | API requests, JSON parsing |
| `jupyter-labs-webscraping_solved.ipynb` | Web scraping from Wikipedia | BeautifulSoup, HTML parsing |
| `labs-jupyter-spacex-Data wrangling_solved.ipynb` | Data cleaning & preprocessing | Missing values, feature engineering |
| `edataviz_solved.ipynb` | Exploratory Data Analysis | Matplotlib, Seaborn, statistics |
| `jupyter-labs-eda-sql-coursera_sqlite_solved.ipynb` | SQL data analysis | Complex queries, aggregations |
| `lab_jupyter_launch_site_location_solved.ipynb` | Geospatial analysis with Folium | Interactive maps, proximity analysis |
| `SpaceX_Machine_Learning_Prediction.ipynb` | ML classification models | Logistic Regression, SVM, Decision Trees, KNN |

### 🖥️ Interactive Applications

| File | Description |
|------|-------------|
| `spacex-dash-app.py` | Main Plotly Dash dashboard |
| `4.7_Dash_interactivity.py` | Dash interactivity components |

### 📁 Data Files

| File | Description |
|------|-------------|
| `spacex_launch_dash.csv` | Cleaned dataset (56 launches) |
| `SpaceX Launch Records Dashboard.jpg` | Dashboard screenshots |
| `SpaceX Launch Records Dashboard_1.jpg` | Additional views |
| `SpaceX Launch Records Dashboard_2.jpg` | Result visualizations |

---

## 🔬 Complete Project Workflow

### Phase 1: Data Collection

**Objective:** Gather comprehensive Falcon 9 launch data

**Methods:**
- **SpaceX REST API**: Official launch records, booster data, payload information
- **Web Scraping**: Historical data from Wikipedia tables

**Dataset Overview:**
- **56 launches** (2010-2020)
- **17+ features** extracted
- **4 launch sites** analyzed
- **5 booster versions** tracked

---

### Phase 2: Data Wrangling

**Objective:** Clean and prepare data for analysis

**Key Tasks:**
- Missing value treatment
- Feature engineering (created binary `Class` variable)
- Data standardization
- Outlier detection

**Outcome:** Clean dataset ready for analysis

---

### Phase 3: Exploratory Data Analysis

#### A. Visual EDA (Python)

**Analysis Performed:**
- Launch success trends over time
- Launch site performance comparison
- Payload mass impact on success
- Orbit type effects
- Booster version evolution

**Key Visualizations:**
- Scatter plots: Flight number vs. success
- Correlation heatmaps
- Bar charts: Launch site performance
- Distribution plots: Payload mass
- Time series: Success rate trends

#### B. SQL Analysis

**Database Queries:**
- Success rates by launch site
- Payload statistics analysis
- Booster performance comparison
- Temporal trend discovery
- Complex multi-table joins

**SQL Insights:**
- KSC LC-39A: Highest success rate (76.9%)
- Heavy payloads: Lower success probability
- Success improved 50% from 2010 to 2020
- Orbit type significantly impacts outcomes

---

### Phase 4: Interactive Visual Analytics

#### A. Folium Geospatial Analysis

**Features:**
- Interactive launch site maps (4 locations)
- Color-coded success/failure markers
- Proximity calculations to coastlines
- Landing zone mapping

**Geographic Insights:**
- Launch sites strategically near coasts
- Ocean proximity enables safe landings
- KSC LC-39A has infrastructure advantages

#### B. Plotly Dash Dashboard

**Dashboard Components:**

1. **Launch Site Dropdown**
   - "All Sites" or specific selection
   - Dynamic filtering

2. **Payload Range Slider**
   - 0-10,000 kg range
   - Real-time updates

3. **Success Pie Chart**
   - Site distribution (All view)
   - Success vs. Failure (Single site)

4. **Payload-Success Scatter Plot**
   - X-axis: Payload Mass (kg)
   - Y-axis: Outcome (0/1)
   - Color: Booster Version

---

### Phase 5: Predictive Analysis (Machine Learning)

**Data Preparation:**
- StandardScaler normalization
- 80/20 train-test split
- 10-fold cross-validation

**Models Developed:**

| Model | Algorithm | Optimization |
|-------|-----------|--------------|
| Logistic Regression | Classification | GridSearchCV |
| Support Vector Machine | SVM | GridSearchCV |
| Decision Tree | CART | GridSearchCV |
| K-Nearest Neighbors | KNN | GridSearchCV |

**Evaluation Metrics:**
- Accuracy Score
- Confusion Matrix
- Precision, Recall, F1-Score

---

## 🏆 Key Findings & Insights

### Launch Success Factors

**1. Launch Site (Strongest Factor)**
| Site | Success Rate |
|------|--------------|
| KSC LC-39A | 76.9% |
| VAFB SLC-4E | 61.5% |
| CCAFS SLC-40 | 53.8% |

**2. Payload Mass (Negative Correlation: -0.35)**
- Light (<5,000 kg): 70% success
- Heavy (>10,000 kg): 30% success

**3. Orbit Type**
- LEO/VLEO: 70-75% success
- GTO/ES-L1: 40-50% success

**4. Booster Reusability**
- First flight: 40% success
- Fourth+ flight: 75% success

**5. Temporal Trends**
- 2010-2013: 20% success
- 2018-2020: 80% success

---

## 📊 Model Performance

### Results Summary

| Model | Test Accuracy | Best Parameters |
|-------|---------------|-----------------|
| **Logistic Regression** | 83.33% | C=0.01, penalty='l2' |
| **Support Vector Machine** | 83.33% | C=1.0, kernel='sigmoid' |
| **Decision Tree** | 87.67% | max_depth=2, criterion='gini' |
| **K-Nearest Neighbors** | 84.82% | n_neighbors=10 |

### Best Model: Decision Tree (87.67%)

**Why it excelled:**
- Captured non-linear relationships
- Handled feature interactions naturally
- Robust to outliers
- Interpretable decision rules

---

## 💡 Business Recommendations

### For Competing Space Companies

**1. Bidding Strategy**
- Use 83-87% success probability for cost modeling
- Adjust bids based on payload mass and orbit type
- Price heavy GTO missions with premium

**2. Operational Insights**
- Invest in launch site infrastructure (KSC-style)
- Optimize for lighter payload missions initially
- Focus on LEO/ISS profiles for higher success

**3. Risk Management**
- Heavy payloads (>8,000 kg): Higher risk
- GTO missions: Require contingency planning
- First flights: Need additional reserves

---

## 🛠️ Technologies Used

### Core Technologies

**Programming**
- Python 3.11

**Data Collection**
- Requests (API)
- BeautifulSoup (Web scraping)

**Data Processing**
- Pandas
- NumPy

**Visualization**
- Matplotlib
- Seaborn
- Plotly
- Folium

**Dashboard**
- Dash
- Plotly Dash

**Database**
- SQL (IBM DB2, SQLite)

**Machine Learning**
- Scikit-learn
  - LogisticRegression
  - SVC
  - DecisionTreeClassifier
  - KNeighborsClassifier
  - GridSearchCV
  - StandardScaler

**Development**
- Jupyter Notebook
- GitHub

---

## 📦 Installation & Setup

### Prerequisites
```bash
Python 3.11+
pip package manager
Jupyter Notebook
```

### Clone Repository
```bash
git clone https://github.com/YourUsername/spacex-falcon9-prediction.git
cd spacex-falcon9-prediction
```

### Install Dependencies
```bash
pip install pandas numpy matplotlib seaborn plotly dash folium scikit-learn requests beautifulsoup4 sqlalchemy
```

### Run Notebooks
```bash
jupyter notebook
```

### Run Dashboard
```bash
python spacex-dash-app.py
```
Access at: `http://localhost:8050`

---

## 🎓 Project Context

### IBM Data Science Professional Certificate - Capstone

This project demonstrates proficiency in:

✅ Data collection (API & web scraping)  
✅ Data wrangling & preprocessing  
✅ Exploratory data analysis (visual & SQL)  
✅ Interactive visualization  
✅ Geospatial analysis  
✅ Machine learning model development  
✅ Hyperparameter optimization  
✅ Model evaluation & comparison  
✅ Business insight generation  
✅ Technical communication  

---

## 📈 Project Impact

### Achievements

- Processed **56 launches** across **10 years**
- Analyzed **17+ features** for patterns
- Built **4 optimized ML models**
- Created **fully interactive dashboard**
- Generated **10+ SQL insights**
- Mapped **4 launch sites** geospatially

### Business Value

- **Cost Estimation**: 83-87% confidence in predictions
- **Risk Quantification**: Clear failure probability understanding
- **Competitive Intelligence**: Data-driven SpaceX insights
- **Strategic Planning**: Informed market entry decisions

---

## 🚀 Future Enhancements

**Potential Improvements:**

1. **Expanded Dataset**
   - Include 2021-2025 launches
   - Add weather conditions
   - Incorporate real-time telemetry

2. **Advanced Models**
   - Ensemble methods (Random Forest, XGBoost)
   - Neural networks
   - Time series forecasting

3. **Additional Features**
   - Landing leg deployment metrics
   - Grid fin performance
   - Atmospheric conditions

4. **Enhanced Dashboard**
   - Predictive cost calculator
   - Real-time launch tracker
   - 3D trajectory visualizations

---

## 👤 Author

**DatafusAI**

- Organization: Kuwait AI
- Project: IBM Data Science Capstone
- Date: December 2024
- GitHub: [@KuwaitAI](https://github.com/KuwaitAI)

---

## 🙏 Acknowledgments

- **IBM & Coursera** - Data Science Professional Certificate
- **SpaceX** - Publicly available launch data
- **Wikipedia Contributors** - Comprehensive launch records
- **Open-Source Community** - Amazing tools and libraries

---

## 📄 License

This project is part of the IBM Data Science Professional Certificate program and is intended for educational purposes.

---

<div align="center">

### ⭐ Star this repository if you found it helpful!

**Made with ❤️ for Data Science**

![Visitors](https://visitor-badge.laobi.icu/badge?page_id=kuwaitai.spacex-prediction)

</div>
