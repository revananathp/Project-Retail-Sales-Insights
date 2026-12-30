# Project-Retail-Sales-Insights

# 📊 Sales Data Analysis for Retail Store

### Turning Retail Sales Data into Meaningful Business Insights

\<p align="center">   \<img src="[https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white](https://img.shields.io/badge/Python-3.x-blue?logo=python\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/Streamlit-Web%20App-FF4B4B?logo=streamlit&logoColor=white](https://img.shields.io/badge/Streamlit-Web%20App-FF4B4B?logo=streamlit\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/Statistics-Data%20Analysis-green](https://img.shields.io/badge/Statistics-Data%20Analysis-green)" />   \<img src="[https://img.shields.io/badge/Status-Completed-success](https://img.shields.io/badge/Status-Completed-success)" /> \</p>

---

## 📌 Project Overview

This project focuses on analyzing retail store sales data using Python and statistical techniques.

The application generates a synthetic dataset of 20 products across four product categories and performs descriptive and inferential statistical analysis to understand sales performance.

An interactive web application built with **Streamlit** allows users to explore sales data, understand statistical results, and visualize product category performance.

## 🎯 Project Objectives

- Analyze retail sales data using statistical methods.
- Calculate important descriptive statistics.
- Understand sales distribution and variations.
- Perform hypothesis testing to compare average sales against a target of 20 units.
- Calculate a 95% confidence interval.
- Visualize sales performance across different product categories.

## 🛠️ Technologies & Libraries Used

| Technology       | Purpose                                         |
| ---------------- | ----------------------------------------------- |
| Python           | Core programming language                       |
| Pandas           | Data manipulation and analysis                  |
| NumPy            | Numerical operations and data generation        |
| SciPy            | Statistical calculations and hypothesis testing |
| Matplotlib       | Data visualization                              |
| Seaborn          | Statistical visualizations                      |
| Streamlit        | Interactive web application                     |
| Jupyter Notebook | Exploratory analysis                            |

## 📂 Dataset Information

The project uses a synthetic dataset containing 20 products distributed across four categories.

**Product Categories:**

- Electronics
- Clothing
- Home
- Sports

**Dataset Features:**

| Column       | Description               |
| ------------ | ------------------------- |
| product_id   | Unique product identifier |
| product_name | Product name              |
| category     | Product category          |
| units_sold   | Number of units sold      |
| sale_date    | Date of sale              |

The units sold values are generated using a Poisson distribution.

## 📈 Statistical Analysis

### 1. Descriptive Statistics

The following statistical measures are calculated:

- **Mean:** Average number of units sold.
- **Median:** Middle value of sales distribution.
- **Mode:** Most frequently occurring sales quantity.
- **Variance:** Measures the spread of sales data.
- **Standard Deviation:** Measures variation from the mean.
- **Category Statistics:** Total and average sales by category.

### 2. Inferential Statistics

**Confidence Interval (95%)**

Calculates a confidence interval for the population mean of units sold.

**Hypothesis Testing (One-Sample t-test)**

Tests whether the average number of units sold is significantly different from 20.

- Null Hypothesis (H₀): Mean sales = 20 units.
- Alternative Hypothesis (H₁): Mean sales ≠ 20 units.
- Significance Level (α): 0.05.

The p-value is used to determine whether to reject or fail to reject the null hypothesis.

## 📊 Data Visualizations

The application includes three major visualizations:

1. **Histogram:** Displays the distribution of units sold, including mean, median, and mode.
2. **Boxplot:** Shows the distribution and spread of sales across product categories.
3. **Bar Plot:** Compares total units sold across different product categories.

## 📁 Project Structure

```text
sales-data-analysis/
│
├── app.py
│
├── code.ipynb
│
├── Requirements.txt
│
└── README.md
```

## ⚙️ Installation & Setup

Follow these steps to run the project on your local machine.

### Step 1: Clone the Repository

Open your terminal or VS Code terminal and execute:

```bash
git clone https://github.com/revananathp/Project-Retail-Sales-Insights.git
```

### Step 2: Navigate to the Project Folder

```bash
cd Project-Retail-Sales-Insights
```

### Step 3: Use IDE - VSCode (Recommended)


### Step 4: Install Required Libraries

```bash
pip install -r requirements.txt
```

### Step 5: Run the Streamlit Application

```bash
streamlit run app.py
```

### Step 6: Open the Application

Streamlit will provide a local URL in your terminal.

Open the URL in your browser:

```text
http://localhost:8501
```

You can now explore the Sales Data Analysis application!

## ▶️ Run the Jupyter Notebook (Optional)

If you want to explore the notebook separately, execute:

```bash
jupyter notebook
```

Open `code.ipynb` from the Jupyter interface.

## 💡 Key Learnings

Through this project, I gained practical experience in:

- Working with Python data analysis libraries.
- Generating and analyzing synthetic datasets.
- Understanding descriptive and inferential statistics.
- Performing hypothesis testing using SciPy.
- Calculating confidence intervals.
- Creating statistical visualizations.
- Building interactive applications using Streamlit.

## 🔮 Future Improvements

- Integrate real-world retail sales datasets.
- Add interactive filters for product categories.
- Include monthly and yearly sales trend analysis.
- Add more advanced statistical techniques.
- Deploy the application online for public access.




\<p align="center">   \<b>Built with Python, Statistics & Streamlit ❤️\</b> \</p>
