# purchase-behaviour-analysis
Analysis of customer purchase behaviour using Python, Exploratory Data Analysis (EDA), and statistical hypothesis testing to uncover purchasing patterns and business insights.  Copy description
Purchase Behaviour Analysis


**Project Overview**

This project explores customer purchase behaviour using Exploratory Data Analysis (EDA) and statistical hypothesis testing on retail transaction data (550,068 initial records across 12 demographic and product features). The goal is to examine customer demographics, evaluate spending patterns across segments, and test business assumptions using formal statistical methods.

**Dataset Summary**

• Dataset Source: Black Friday Sales Dataset (train.csv)
• Initial Shape: 550,068 rows × 12 columns
• Cleaned Shape: 166,821 rows × 12 columns (after dropping incomplete rows where missing values exceeded 30% in Product_Category_2 and Product_Category_3)
• Features: User_ID, Product_ID, Gender, Age, Occupation, City_Category, Stay_In_Current_City_Years, Marital_Status, Product_Category_1, Product_Category_2, Product_Category_3, and Purchase

**Methodology & Workflow**

1. Data Inspection & Cleaning:
	• Audited missing values and removed records exceeding the 30% null threshold (Product_Category_2 and Product_Category_3).
	• Standardized Stay_In_Current_City_Years by replacing "4+" with 4 and converting the column to integer type.
2. Feature Encoding:
	• Applied LabelEncoder (scikit-learn) to encode categorical variables (Product_ID, Gender, Age, and City_Category) into numerical values.
3. Exploratory Data Analysis (EDA):
	• Top Age Group: 26–35 (219,587 transactions), followed by 36–45 (110,013) and 18–25 (99,660).
	• Gender Distribution: Male shoppers account for 414,259 transactions (~75.3%) vs. Female shoppers at 135,809 (~24.7%).
	• City Distribution: City_Category B leads with 231,173 purchases, followed by C (171,175) and A (147,720).
	• City Tenure: Customers living in their current city for 1 year represent the largest buyer group (193,821 transactions).
4. Statistical Hypothesis Testing (α = 0.05):
	• 1-Sample T-Test: Tested whether the average purchase made by females aged 18–25 is still 10,000.
	• 1-Sample Proportion Z-Test: Tested whether women still account for 35% of purchases above 10,000.
	• 2-Sample Independent T-Test: Tested whether married and unmarried customers spend different amounts.
	• Chi-Square Test of Independence: Tested whether Age group affects Marital_Status.

**Hypothesis Testing Results**


#Question	Statistical Test	Test Statistic & p-value	Conclusion (α = 0.05)
-Is the average purchase for females aged 18–25 still 10,000?
	=One-Sample T-Test (n = 25)	t = 2.27, p = 0.0326	Reject H₀: The average purchase is no longer 10,000.
-Do women still represent 35% of purchases > 10,000?
	=Proportion Z-Test	z = -113.85, p < 0.0001	Reject H₀: The proportion of women spending > 10,000 is not 35%.
-Do married customers spend more than unmarried customers?
	=Two-Sample T-Test	p = 0.0601	Fail to Reject H₀: Married and unmarried customers spend the same amount.
-Does age group affect marital status?
	=Chi-Square Contingency Test	p < 0.0001	Reject H₀: There is a statistically significant relationship between age group and marital status.

Hypothesis Testing ResultsExport to Sheets

#Tech Stack

• Language: Python 3
• Libraries: pandas, scipy, statsmodels, scikit-learn

#How to Run

1. Clone the repository:bash
git clone https://github.com/kartikeya0006/purchase-behaviour-analysis.git
cd purchase-behaviour-analysis
Use code with caution.
2. Install the required packages:bash
pip install -r requirements.txt
Use code with caution.
3. Download the Black Friday Sales dataset (train.csv), place it in a data/ folder (data/train.csv), and run purchase_behaviour_analysis.ipynb.
