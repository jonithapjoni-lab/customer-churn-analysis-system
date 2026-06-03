# Customer Churn Analysis System

## Project Overview

The Customer Churn Analysis System is a Python-based data analytics project that helps identify customers who are likely to leave a business (churn). The project generates synthetic customer data, performs exploratory data analysis (EDA), analyzes customer behavior patterns, and visualizes factors that influence churn.

This project demonstrates how data analytics can be used to improve customer retention and support business decision-making.

---

##  Features

* Generate synthetic customer data
* Data preprocessing and cleaning
* Customer churn identification
* Statistical analysis of customer attributes
* Gender-wise churn analysis
* Active member vs churn analysis
* Correlation analysis between customer features
* Data visualization using charts and graphs

---

##  Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn

---

##  Dataset Attributes

| Column Name     | Description                                       |
| --------------- | ------------------------------------------------- |
| Customer_ID     | Unique customer identifier                        |
| Age             | Customer age                                      |
| Gender          | Male or Female                                    |
| Tenure          | Number of years as a customer                     |
| Balance         | Account balance                                   |
| CreditScore     | Customer credit score                             |
| EstimatedSalary | Estimated annual salary                           |
| NumOfProducts   | Number of products used                           |
| IsActiveMember  | Active member status (0 = No, 1 = Yes)            |
| Churn           | Customer churn status (0 = Retained, 1 = Churned) |

---

##  Churn Logic

Customers are marked as churned when:

* They are inactive members (`IsActiveMember = 0`)
* Their account balance is below ₹50,000

This rule is used to simulate customer churn behavior in the dataset.

---

##  Analysis Performed

### Data Exploration

* Dataset overview
* Missing value detection
* Statistical summary generation

### Customer Behavior Analysis

* Churn rate calculation
* Age-wise churn analysis
* Gender-wise churn analysis
* Active member vs churn comparison

### Correlation Analysis

* Relationship between customer attributes
* Feature impact on churn behavior

---

##  Visualizations

The project generates the following visual reports:

1. Churn Count Bar Chart
2. Age Distribution Histogram
3. Balance vs Churn Scatter Plot
4. Balance Distribution by Churn Box Plot
5. Correlation Heatmap

---

##  Output

The system provides:

* Customer churn statistics
* Behavioral insights
* Visual analytics reports
* Correlation analysis
* Business recommendations

---

##  Key Insights

* Inactive customers are more likely to churn.
* Customers with lower account balances show higher churn rates.
* Customer engagement plays a significant role in retention.
* Product usage and tenure can influence customer loyalty.

---

##  Learning Outcomes

* Exploratory Data Analysis (EDA)
* Customer behavior analytics
* Data preprocessing techniques
* Statistical analysis using Pandas
* Data visualization using Matplotlib and Seaborn
* Business intelligence and customer retention strategies

---

##  Future Enhancements

* Machine Learning-based churn prediction
* Real-world banking dataset integration
* Customer segmentation analysis
* Interactive dashboard using Streamlit or Power BI
* Automated customer retention recommendations

---

##  Conclusion

The Customer Churn Analysis System helps organizations understand customer behavior and identify potential churn risks. By analyzing customer activity, account balances, and demographic information, businesses can take proactive measures to improve customer satisfaction and retention.
<img width="826" height="601" alt="Screenshot 2026-06-03 104127" src="https://github.com/user-attachments/assets/f3ee49f6-f2b6-4329-b510-3ee8dab1a8d5" />
<img width="853" height="595" alt="Screenshot 2026-06-03 104137" src="https://github.com/user-attachments/assets/45142d66-56a8-448f-ad72-80b0b9692d7b" />
<img width="800" height="597" alt="Screenshot 2026-06-03 104146" src="https://github.com/user-attachments/assets/6bad4bdb-7bbf-4769-b9fe-97c74580a2dc" />
<img width="958" height="591" alt="Screenshot 2026-06-03 104155" src="https://github.com/user-attachments/assets/5bd03549-d4aa-4684-ba3b-a0ff711e3f3f" />
<img width="862" height="690" alt="Screenshot 2026-06-03 104205" src="https://github.com/user-attachments/assets/6a7cef65-ecfd-452c-a380-6c5938c1cca4" />




