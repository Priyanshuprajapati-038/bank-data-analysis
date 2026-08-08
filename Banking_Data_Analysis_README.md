# 🏦 Banking Data Analysis

## 📌 Project Overview
This project focuses on performing Exploratory Data Analysis (EDA) on banking customer data to understand customer demographics, financial characteristics, banking behavior, income segments, loyalty classification, and risk categories.

The analysis was performed using Python, Pandas, NumPy, Matplotlib, and Seaborn to explore the dataset, identify patterns, segment customers, and generate meaningful visual insights.

---

## 🎯 Project Objectives
- Analyze customer demographics and banking characteristics.
- Understand customer income distribution.
- Create income bands for customer segmentation.
- Analyze credit card ownership and balances.
- Examine bank loans, deposits, savings, and business lending.
- Study customer loyalty classifications.
- Analyze customer risk-weighting categories.
- Explore customers by nationality, occupation, gender, and other categorical variables.
- Perform univariate and bivariate analysis using visualizations.

---

## 📂 Dataset
The project uses a banking dataset named `Banking.csv`.

### Dataset Overview
| Attribute | Details |
| :--- | :--- |
| **Rows** | 3,000 |
| **Columns** | 25 |
| **Data Type** | Numerical & Categorical |
| **Dataset File** | `Banking.csv` |

### 📋 Important Features
| Column | Description |
| :--- | :--- |
| **Client ID** | Unique customer identifier |
| **Name** | Customer name |
| **Age** | Customer age |
| **Location ID** | Customer location identifier |
| **Joined Bank** | Bank joining information |
| **Banking Contact** | Banking contact information |
| **Nationality** | Customer nationality group |
| **Occupation** | Customer occupation |
| **Fee Structure** | Customer fee category |
| **Loyalty Classification** | Customer loyalty category |
| **Estimated Income** | Estimated customer income |
| **Superannuation Savings** | Customer superannuation savings |
| **Amount of Credit Cards** | Number of credit cards |
| **Credit Card Balance** | Credit card balance |
| **Bank Loans** | Customer bank loan amount |
| **Bank Deposits** | Customer bank deposit amount |
| **Checking Accounts** | Checking account balance |
| **Saving Accounts** | Saving account balance |
| **Foreign Currency Account** | Foreign currency account balance |
| **Business Lending** | Business lending amount |
| **Properties Owned** | Number of properties owned |
| **Risk Weighting** | Customer risk category |
| **BRId** | Banking-related identifier |
| **GenderId** | Gender identifier |
| **IAId** | Identifier/category field |

---

## 🛠️ Technologies & Tools
- **Python**: Core programming language
- **Pandas**: Data manipulation and analysis
- **NumPy**: Numerical operations
- **Matplotlib**: Data visualization
- **Seaborn**: Statistical visualization
- **Google Colab**: Development environment

---

## 🔍 Analysis Performed

### 1️⃣ Data Exploration
The dataset was initially explored using:
- Dataset shape
- Data types
- Non-null values
- Descriptive statistics
- Frequency distributions
- Numerical and categorical analysis

### 2️⃣ Income Segmentation
Customers were segmented into three income categories:
| Income Band | Income Range | Customers |
| :--- | :--- | :--- |
| **Low** | < 100,000 | 1,027 |
| **Medium** | 100,000 – < 300,000 | 1,517 |
| **High** | ≥ 300,000 | 456 |

> **Key observation:** The Medium income segment represents the largest customer group.

### 3️⃣ Credit Card Analysis
Credit card ownership was analyzed to understand customer banking behavior.
| Credit Cards | Customers |
| :--- | :--- |
| **1** | 1,922 |
| **2** | 765 |
| **3** | 313 |

> **Key observation:** Most customers have one credit card.

### 4️⃣ Customer Demographics
Customer nationality was analyzed to understand the demographic distribution.
| Nationality | Customers |
| :--- | :--- |
| **European** | 1,309 |
| **Asian** | 754 |
| **American** | 507 |
| **Australian** | 254 |
| **African** | 176 |

*Gender distribution was also analyzed using the `GenderId` field.*

### 5️⃣ Loyalty Classification Analysis
Customers were analyzed based on their loyalty classification.
| Loyalty Classification | Customers |
| :--- | :--- |
| **Jade** | 1,331 |
| **Silver** | 767 |
| **Gold** | 585 |
| **Platinum** | 317 |

> **Key observation:** Jade is the largest loyalty classification.

### 6️⃣ Risk Analysis
The distribution of customers across risk-weighting categories was analyzed.
| Risk Weighting | Customers |
| :--- | :--- |
| **1** | 836 |
| **2** | 1,222 |
| **3** | 460 |
| **4** | 322 |
| **5** | 160 |

> **Key observation:** Risk Weighting 2 is the most common category.

### 7️⃣ Univariate & Bivariate Analysis
The project uses Matplotlib and Seaborn to perform:
- Univariate categorical analysis
- Bivariate analysis
- Gender-wise comparisons
- Nationality-wise comparisons
- Income distribution analysis
- Customer distribution analysis
- Numerical variable visualization

---

## 📊 Key Findings
- The dataset contains **3,000** banking customers and **25** attributes.
- The **Medium** income segment is the largest with **1,517** customers.
- **1,922** customers have one credit card.
- **European** customers represent the largest nationality group (**1,309** customers).
- **Jade** is the largest loyalty classification with **1,331** customers.
- **Risk Weighting 2** is the most common risk category with **1,222** customers.
- Customers own between **0 and 3** properties, with **2 properties** being the most common category.

---

## 📈 Visualizations
The project includes visualizations covering:
- 📊 Income Band Distribution
- 👥 Customer Demographics
- 💳 Credit Card Ownership
- 🌍 Nationality Distribution
- 💼 Occupation Distribution
- 💰 Fee Structure
- ⭐ Loyalty Classification
- 🏠 Properties Owned
- ⚠️ Risk Weighting
- 👨‍👩‍👧 Gender-Based Analysis
- 🌍 Nationality-Based Comparisons
- 📈 Numerical Distributions

---

## 📁 Project Structure
```text
Banking-Data-Analysis/
│
├── Banking_Analysis.ipynb
├── Banking.csv
└── README.md
```

---

## 🚀 How to Run the Project

### 1. Clone the Repository
```bash
git clone <your-repository-url>
```

### 2. Open the Notebook
Open `Banking_Analysis.ipynb` using **Google Colab** or **Jupyter Notebook**.

### 3. Add the Dataset
Make sure `Banking.csv` is available in the working environment.

### 4. Run the Notebook
Execute the notebook cells sequentially to reproduce the analysis and visualizations.

---

## 💡 Skills Demonstrated
- Python Programming
- Data Analysis & Exploratory Data Analysis (EDA)
- Data Cleaning & Exploration
- Customer Segmentation
- Categorical & Numerical Analysis
- Data Visualization
- Banking Analytics
- Statistical Analysis
- **Libraries used:** `Pandas`, `NumPy`, `Matplotlib`, `Seaborn`

---

## 🎓 Project Outcome
This project demonstrates the ability to transform raw banking customer data into structured insights through exploratory analysis, customer segmentation, statistical summaries, and data visualization. It highlights practical skills in analyzing customer behavior and financial attributes using Python-based data analytics tools.

---

## 👨‍💻 Author
**Priyanshu Prajapati**  
*B.Tech Student \| Aspiring Data Analyst*  

⭐ *If you find this project useful, consider giving the repository a star!*
