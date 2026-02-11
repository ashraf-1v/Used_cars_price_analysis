# Analysis of Factors Affecting Used Car Prices

## Machine Learning Laboratory - Final Project

**Course:** Machine Learning - Practical  
**Student:** Ashraf Wadeea Al-Absi  
**Date:** February 2026

---

## 📋 Project Overview

This project analyzes the key factors that influence used car prices through comprehensive data analysis. We identify and quantify relationships between vehicle characteristics (age, mileage, condition) and selling prices to provide actionable insights for the used car market.

### Objectives
1. Identify primary factors affecting used car prices
2. Quantify relationships between vehicle attributes and price
3. Analyze price trends across vehicle categories
4. Provide evidence-based recommendations

---

##  Dataset

- **File:** `car_prices.csv`
- **Size:** ~558,838 rows × 16 columns
- **Source:** Used car auction data

### Key Features
- `year` - Manufacturing year
- `make` - Brand/manufacturer
- `model` - Vehicle model
- `body` - Body type (SUV, Sedan, etc.)
- `odometer` - Mileage in miles
- `condition` - Condition rating (1-50)
- `sellingprice` - Actual selling price (target variable)
- `mmr` - Manheim Market Report value

---

## 🚀 Quick Start

### Prerequisites

- Python 3.8 or higher
- pip (Python package installer)

### Installation

1. **Clone or download this repository**
   ```bash
   cd "Used_cars_price_analysis"
   ```

2. **Install required packages**
   ```bash
   pip install -r requirements.txt
   ```

3. **Ensure dataset is in the same directory**
   - Make sure `car_prices.csv` is in the project folder

### Running the Analysis

1. **Open Jupyter Notebook**
   ```bash
   jupyter notebook
   ```

2. **Open the analysis notebook**
   - Navigate to `car_analysis_final.ipynb`
   - Click to open

3. **Run all cells**
   - Click `Kernel` → `Restart & Run All`
   - Or run cells individually with `Shift + Enter`

---

## 📁 Project Structure

```
Used_cars_price_analysis/
│
├── car_prices.csv                      # Dataset
├── car_analysis_final.ipynb            # Main analysis notebook
├── Project_Documentation.docx          # Comprehensive documentation
├── requirements.txt                    # Python dependencies
├── README.md                           # This file
└── متطلبات_المشروع_النهائي_ML_م_أيمن_الطينة.pdf  # Project requirements
```

---

## 🔍 Analysis Workflow

### 1. Environment Setup
- Import libraries (pandas, numpy, matplotlib, seaborn)
- Configure visualization settings

### 2. Data Loading
- Load CSV file
- Display basic information
- Show statistical summary

### 3. Data Cleaning
- **Missing Values:** Fill numerical with median, text with 'Unknown'
- **Duplicates:** Remove duplicate rows
- **Outliers:** Filter extreme values
  - Years: 2000+
  - Mileage: 0-250,000 miles
  - Price: $1,000-$100,000

### 4. Exploratory Data Analysis (EDA)

#### 4.1 Distribution Analysis
- Histograms for Year, Mileage, Price, Condition
- Understanding data spread and patterns

#### 4.2 Categorical Analysis
- Top 10 brands (bar chart)
- Body type distribution (pie chart)

#### 4.3 Correlation Analysis
- Correlation matrix heatmap
- Identify relationships between factors and price

#### 4.4 Factor Impact Visualization
- Scatter plots: Mileage vs Price, Year vs Price
- Visual proof of relationships

#### 4.5 Price Trends
- Line plot: Price trend by manufacturing year
- Bar chart: Average price by brand

### 5. Key Findings
- Summary of correlation values
- Price statistics
- Actionable insights

### 6. Conclusions & Recommendations
- Ranked factors by impact
- Recommendations for buyers, sellers, and dealers

---

##  Key Findings

### Five Primary Factors Affecting Used Car Prices

1. **Market Value (MMR)** - r > 0.9
   - Strongest predictor of selling price

2. **Vehicle Age (Year)** - r ≈ 0.6-0.7
   - Strong positive correlation
   - Newer vehicles command premium prices

3. **Mileage (Odometer)** - r ≈ -0.4 to -0.5
   - Moderate negative correlation
   - Higher mileage reduces value

4. **Condition Rating** - r ≈ 0.3-0.4
   - Moderate positive correlation
   - Better condition justifies higher prices

5. **Brand and Body Type**
   - Categorical factors creating price segments
   - Premium brands command higher prices

---

##  Recommendations

### For Buyers:
- Target vehicles 3-5 years old for best value
- Prioritize low-mileage vehicles (<50,000 miles)
- Check condition ratings (aim for >35/50)
- Use MMR as pricing benchmark

### For Sellers:
- Maintain vehicle condition to maximize price
- Keep service records
- Time sales when vehicle is newer
- Highlight low mileage in listings

### For Dealers:
- Stock newer vehicles with lower mileage
- Invest in reconditioning
- Price based on MMR with adjustments
- Focus on popular brands

---

## 🛠️ Technologies Used

- **Python 3.x**
- **pandas** - Data manipulation and analysis
- **numpy** - Numerical computing
- **matplotlib** - Data visualization
- **seaborn** - Statistical data visualization
- **Jupyter Notebook** - Interactive development environment

---

## 📊 Visualizations

The project includes:
- 4 distribution histograms
- 2 scatter plots
- 2 bar charts
- 1 pie chart
- 1 correlation heatmap
- 1 line plot

All visualizations are professionally styled with clear labels and legends.

---

## 🔧 Troubleshooting

### Common Issues

**Issue:** `ModuleNotFoundError: No module named 'pandas'`  
**Solution:** Install requirements: `pip install -r requirements.txt`

**Issue:** `FileNotFoundError: car_prices.csv`  
**Solution:** Ensure the CSV file is in the same directory as the notebook

**Issue:** Encoding errors with Arabic text  
**Solution:** Ensure your system supports UTF-8 encoding

---

## 📝 Notes

- The analysis uses clean, well-commented code
- All visualizations are publication-ready
- Statistical methods are properly applied
- Results are reproducible

---

## 📄 Documentation

For detailed documentation, see:
- `Project_Documentation.docx` - Complete project documentation
- Notebook cells contain inline explanations
- Code comments explain each step

---

##  Academic Compliance

This project satisfies all requirements for:
- **المشروع الأول – تحليل البيانات (Data Analysis)**

Requirements met:
- ✅ Complex dataset selection
- ✅ Data cleaning (missing values, duplicates, outliers)
- ✅ Exploratory Data Analysis (EDA)
- ✅ Insights extraction and discussion
- ✅ Professional report

---

##  Acknowledgments

- Course: Machine Learning - Practical
- Instructor: م/ أيمن الطينة
- Dataset: Used car auction data

---

**Project Status:** ✅ Complete  
**Last Updated:** February 2026

---

## 🚀 Quick Command Reference

```bash
# Install dependencies
pip install -r requirements.txt

# Start Jupyter Notebook
jupyter notebook

# Alternative: JupyterLab
jupyter lab

# Run notebook from command line (optional)
jupyter nbconvert --to notebook --execute car_analysis_final.ipynb
```