## **Telecom Churn Analysis:**



##### **Project Overview:**



Customer churn is a major challenge in the telecom industry, directly impacting revenue and customer lifetime value.  

This project analyzes customer behavior to identify key drivers of churn using a structured data pipeline, SQL-based feature engineering, and exploratory data analysis (EDA).





##### **Problem Statement:**



The objective of this project is to:

\- Analyze customer churn patterns

\- Identify high-risk customer segments

\- Understand business drivers behind churn

\- Quantify revenue impact due to churn



**The insights from this analysis can help telecom companies design effective retention strategies.**



**Tech Stack \& Tools:**
---



\- \*\*Database:\*\* PostgreSQL (Dockerized)

\- \*\*Query Language:\*\* SQL

\- \*\*Programming Language:\*\* Python

\- \*\*Data Analysis:\*\* Pandas, NumPy

\- \*\*Visualization:\*\* Matplotlib, Seaborn

\- \*\*Machine Learning:\*\* Scikit-learn

\- \*\*Environment:\*\* Jupyter Notebook

\- \*\*Version Control:\*\* Git \& GitHub





##### **Project Architecture \& Data Pipeline:**



The project follows a structured, production-style data workflow to ensure data quality, reproducibility, and clear separation of concerns.







##### **Data** **Pipeline:**



###### 1\. \*\*Raw Data Ingestion\*\*

&nbsp;  - The telecom churn dataset is ingested into a Dockerized PostgreSQL database.

&nbsp;  - Raw data is stored in a staging table (`telecom\_churn\_raw`) without modification.



###### 2\. \*\*Data Cleaning\*\*

&nbsp;  - Data is cleaned and standardized using SQL.

&nbsp;  - Missing and inconsistent values are handled.

&nbsp;  - Clean data is stored in a separate table (`telecom\_churn\_clean`).



###### 3\. \*\*Feature Engineering\*\*

&nbsp;  - Business-driven features such as tenure groups, contract types, engagement metrics, and revenue impact are engineered using SQL.

&nbsp;  - This step ensures features are explainable and aligned with business logic.



###### 4\. \*\*Exploratory Data Analysis (EDA)\*\*

&nbsp;  - Clean data is loaded into Python using SQLAlchemy.

&nbsp;  - Visual and statistical analysis is performed to identify churn patterns and key drivers.



###### 5\. \*\*Modeling 

&nbsp;  - Machine learning models will be trained to predict customer churn based on engineered features.







##### **Key Features:**



The following business-driven features were engineered and analyzed to understand customer churn:



\- **\*\*Tenure Group:\*\*** Categorizes customers into New, Mid-term, and Long-term lifecycle stages.

\- **\*\*Contract Type:\*\*** Identifies churn risk across month-to-month, one-year, and two-year contracts.

\- **\*\*Monthly Charges:\*\*** Captures pricing sensitivity among customers.

\- **\*\*Payment Method:\***\* Highlights churn patterns caused by payment friction.

\- \*\***Internet Service Type**:\*\* Analyzes churn differences across service offerings.

\- \*\***Add-on Engagement:\***\* Aggregated engagement score based on subscribed add-on services.

\- \***\*Revenue at Risk:**\*\* Quantifies potential monthly revenue loss due to churn.





##### **Key Business Insights:**



\- \*\***New customers\***\* show significantly higher churn compared to long-term customers.

\- \*\***Month-to-month contracts**\*\* have the highest churn rate, while long-term contracts reduce churn risk.

\- Customers with **\*\*higher monthly charges\***\* are more likely to churn, indicating pricing sensitivity.

\- \***\*Electronic check**\*\* payment method users churn more than auto-payment users.

\- Customers with \*\***low add-on engagement\*\*** exhibit higher churn.

\- A measurable amount of \*\***monthly revenue is at risk\*\*** due to customer churn, highlighting the need for proactive retention strategies.





###### **How to Run the Project:**



1\. Clone the repository:

&nbsp;  ```bash

&nbsp;  git clone <repository-url>





##### **Repository Structure:**



**Telecom-Churn-Analysis/**

**│**

**├── data/**

**│   └── Telco-Customer-Churn.csv**

**│**

**├── sql/**

**│   ├── data\_loading.sql**

**│   ├── data\_cleaning.sql**

**│   └── feature\_engineering.sql**

**│**

**├── notebooks/**

**│   └── 01\_EDA.ipynb**

**│**

**├── visuals/**

**│**

**├── requirements.txt**

**└── README.md**







