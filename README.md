# Hr-Attrittion_-Analysis-Dashboard

📁 Project Overview

Employee attrition is one of the biggest challenges for HR teams because high turnover directly impacts productivity, hiring cost, training cost, and company culture.
This project aims to analyze employee data, identify factors influencing attrition, and present actionable insights using a Power BI Interactive Dashboard.

The dashboard helps HR teams monitor workforce health, identify patterns, and make data-driven decisions for talent retention.

🎯 Project Objective

To design & develop an HR Analytics Dashboard in Power BI that provides visibility into:

Workforce demographics

Attrition distribution

Key HR KPIs (Attrition Rate, Active employees, Average Age, etc.)

Trends and patterns across gender, education, age groups, and job roles

Problem areas causing high attrition

📌 Problem Statement

The HR Department lacks clarity in several key employee metrics due to absence of structured KPIs and proper reporting.
This project solves the following problems:

🔹 KPI Requirements

Employee Count
No reliable visibility into total workforce strength.

Attrition Count
No standard tracking system to record employees leaving the organization.

Attrition Rate
Unable to measure turnover or compare with industry benchmarks.

Active Employees
No mechanism to distinguish active vs inactive workforce.

Average Age
Lack of demographic visibility affecting succession planning.

📊 Charts & Visualization Requirements

Attrition by Gender
To identify whether one gender is exiting more frequently.

Education Field-wise Attrition
Helps identify qualification segments with higher attrition.

Attrition Rate by Age Group
Helps assess demographic gaps and age-specific turnover trends.

Attrition Rate by Job Role
Shows which job profiles are most unstable.

Attrition Trend Over Time
To identify seasonal or long-term attrition patterns.

Overall Attrition Insights Dashboard
To support HR in forming targeted retention strategies.

💡 Key Insights

✔ Attrition is highest in specific job roles, indicating role-specific dissatisfaction or workload issues.
✔ Male employees show higher attrition compared to females.
✔ Certain age groups contribute more to attrition, especially younger employees.
✔ Employees with Bachelor’s and Master’s degrees show higher attrition than other qualification groups.
✔ Certain departments have significantly higher turnover, demanding focused retention strategies.
✔ Younger workforce shows more mobility, indicating career growth-related attrition.

You can add more insights once you complete your dashboard.

🛠 Tools & Technologies Used

Power BI Desktop

Power Query (ETL)

DAX (KPIs & calculated columns)

Data Modeling (Star Schema)

Excel / CSV HR dataset

⚙️ Key DAX Measures Used
Employee Count = COUNTROWS(Employee_Data)

Attrition Count = CALCULATE(COUNTROWS(Employee_Data), Employee_Data[Attrition] = "Yes")

Attrition Rate = DIVIDE([Attrition Count], [Employee Count], 0)

Active Employees = CALCULATE(COUNTROWS(Employee_Data), Employee_Data[Attrition] = "No")

Average Age = AVERAGE(Employee_Data[Age])


(More measures can be added if you want.)

📂 Project Structure
HR-Attrition-Analysis/
│
├── Data/
│   └── HR_Dataset.xlsx
│
├── PowerBI_File/
│   └── HR_Attrition_Dashboard.pbix
│
├── Images/
│   └── dashboard_screenshot.png
│
└── README.md   <-- You are here

🚀 How to Use This Dashboard

Download the .pbix file

Open it in Power BI Desktop

Refresh data if needed

Interact using slicers (Gender, Education, Job Role, etc.)

Explore insights and export reports

📢 Conclusion

This HR Analytics Dashboard provides critical insights into workforce dynamics and attrition patterns, helping organizations:

Reduce employee turnover

Improve retention strategies

Identify high-risk roles & age groups

Make data-driven HR decisions

This project demonstrates your expertise in Power BI, data cleaning, visualization, and analytical storytelling, making it an excellent portfolio project for Data Analyst roles.
