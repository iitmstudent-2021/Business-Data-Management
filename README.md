# 📊 Business Data Management Project
## Optimization of Product Stocks and Sales Efficiency through Data-Driven Solutions

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://python.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-green.svg)](https://pandas.pydata.org)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-red.svg)](https://scikit-learn.org)

---

## 🎯 Project Overview

This comprehensive academic project for **IIT Madras BS in Data Science & Applications - Business Data Management course** focuses on leveraging data science techniques to optimize inventory management and enhance sales efficiency for a steel trading business. The project demonstrates end-to-end data analysis, from raw business transaction data to actionable insights and predictive models.

### 🏆 Key Achievements
- **Sales Forecasting**: Implemented SARIMA models for 12-month sales predictions
- **Customer Segmentation**: Applied K-Means clustering for targeted marketing strategies
- **Inventory Optimization**: Conducted ABC analysis for efficient stock management
- **Competitive Analysis**: Price benchmarking against market competitors
- **Seasonality Analysis**: Identified seasonal patterns in sales data

---

## 📁 Repository Structure

### 📓 **Core Analysis**
- **[`Final Term/BDM_Project.ipynb`](Final%20Term/BDM_Project.ipynb)** - Main analysis notebook containing:
  - 📈 **Exploratory Data Analysis (EDA)** with comprehensive visualizations
  - 🔮 **Time Series Forecasting** using SARIMA models and Facebook Prophet
  - 👥 **Customer Segmentation** using K-Means clustering
  - 📦 **ABC Analysis** for inventory classification
  - 💰 **Price Comparison Analysis** with competitors
  - 🌡️ **Seasonality Detection** using heatmaps and decomposition

### 📋 **Academic Submissions**
- **[`Final Term/FinalTerm Submission.pdf`](Final%20Term/FinalTerm%20Submission%20Optimization%20of%20Product%20Stocks%20and%20Sales%20Efficiency%20by%20providing%20Data%20Driven%20%20So.pdf)** - Complete final academic report
- **[`Mid Term/Mid Term Submission.pdf`](Mid%20Term/Mid%20Term%20Submission%20Optimization%20of%20Product%20Stocks%20and%20Sales%20Efficiency%20by%20providing%20Data%20Driven%20%20Solutions%20for%20variety%20o.pdf)** - Mid-term progress report
- **[`Proposal/21f2001203_proposal.pdf`](Proposal/21f2001203_proposal.pdf)** - Original project proposal

### 🎨 **Presentation**
- **[`BDM_Ppt.pptx`](BDM_Ppt.pptx)** - Project presentation slides

---

## 🔧 Technical Requirements

```python
# Core Libraries
pandas >= 1.3.0          # Data manipulation and analysis
numpy >= 1.21.0          # Numerical computations
matplotlib >= 3.4.0      # Data visualization
seaborn >= 0.11.0        # Statistical visualizations

# Machine Learning
scikit-learn >= 1.0.0    # ML algorithms and preprocessing
statsmodels >= 0.13.0    # Time series analysis and SARIMA

# Time Series Forecasting
prophet >= 1.0.0         # Facebook Prophet for forecasting

# Additional Tools
jupyter >= 1.0.0         # Interactive notebook environment
```

---

## 🚀 Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com/iitmstudent-2021/Business-Data-Management.git
cd Business-Data-Management
```

### 2. Install Dependencies
```bash
pip install pandas numpy matplotlib seaborn scikit-learn statsmodels prophet jupyter
```

### 3. Launch Analysis
```bash
jupyter notebook "Final Term/BDM_Project.ipynb"
```

### 4. Run Analysis Cells
Execute cells sequentially to reproduce:
- Data loading and preprocessing
- Exploratory data analysis
- Time series forecasting
- Customer segmentation
- Inventory optimization insights

---

## 📊 Data Analysis Highlights

### 🔍 **Exploratory Data Analysis**
- **Data Shape**: Comprehensive analysis of transaction records
- **Statistical Summary**: Descriptive statistics for numerical and categorical variables
- **Distribution Analysis**: Histograms and box plots for outlier detection
- **Correlation Analysis**: Heatmap visualization of feature relationships

### 📈 **Time Series Forecasting**
- **SARIMA Modeling**: Seasonal ARIMA with 12-month seasonality
- **Prophet Implementation**: Facebook's forecasting tool for trend analysis
- **Seasonality Decomposition**: Trend, seasonal, and residual components
- **12-Month Predictions**: Forward-looking sales forecasts with confidence intervals

### 👥 **Customer Segmentation**
- **K-Means Clustering**: 3-cluster segmentation (High, Medium, Low value customers)
- **Customer Profiling**: Revenue-based customer categorization
- **Visualization**: Scatter plots showing customer distribution patterns

### 📦 **Inventory Management**
- **ABC Analysis**: Classification of items by revenue contribution
  - **A Category**: Top 70% revenue contributors (high-demand items)
  - **B Category**: Next 20% revenue contributors (moderate-demand)
  - **C Category**: Bottom 10% revenue contributors (low-demand)
- **Stock Optimization**: Data-driven inventory management recommendations

### 💰 **Competitive Analysis**
- **Price Benchmarking**: Owner prices vs competitor pricing
- **Product Categorization**: Items classified as overpriced, underpriced, or competitive
- **Strategic Insights**: Pricing strategy recommendations

### 🌡️ **Seasonality Analysis**
- **Monthly Sales Heatmap**: Visual representation of seasonal patterns (2017-2024)
- **Seasonality Index**: Quantitative measure of monthly variations
- **Business Intelligence**: Peak and low season identification

---

## 🎯 Key Insights & Recommendations

### 📈 **Sales Forecasting**
- Identified strong seasonal patterns in sales data
- Developed reliable 12-month forecasting models
- Enabled proactive inventory planning

### 👥 **Customer Strategy**
- Segmented customers into actionable categories
- Identified high-value customers for retention programs
- Optimized marketing resource allocation

### 📦 **Inventory Optimization**
- Classified inventory using ABC analysis
- Recommended focused management on Category A items
- Identified slow-moving inventory for clearance

### 💰 **Pricing Strategy**
- Benchmarked against competitor pricing
- Identified overpriced items for price adjustment
- Highlighted competitive advantages in pricing

---

## 📚 Business Impact

### 🎯 **Operational Excellence**
- **Inventory Turnover**: Improved through ABC analysis and demand forecasting
- **Customer Retention**: Enhanced through targeted segmentation strategies
- **Pricing Optimization**: Data-driven pricing decisions vs competitors

### 📊 **Strategic Planning**
- **Seasonal Preparation**: Advance planning for peak/low seasons
- **Resource Allocation**: Optimized based on customer value segments
- **Market Positioning**: Competitive pricing strategy development

---

## 🔄 Future Enhancements

- [ ] **Real-time Dashboard**: Interactive visualization of key metrics
- [ ] **Advanced ML Models**: Deep learning for demand forecasting
- [ ] **Supply Chain Integration**: Vendor performance analysis
- [ ] **Automated Reporting**: Scheduled business intelligence reports

---

## 👨‍🎓 Author

**Academic Project**  
**IIT Madras BS in Data Science & Applications**  
**Course**: Business Data Management  
**Student ID**: 21f2001203

---

## 📄 License

This project is developed for academic purposes as part of the IIT Madras BS in Data Science & Applications curriculum.

---

## 🙏 Acknowledgments

- **IIT Madras** for the comprehensive Business Data Management curriculum
- **Faculty and Mentors** for guidance throughout the project
- **Open Source Community** for the excellent data science tools and libraries

---

*For questions or collaboration opportunities, please feel free to reach out through GitHub issues.*
