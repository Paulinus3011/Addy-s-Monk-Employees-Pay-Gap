# Addy-s-Monk-Employees-Pay-Gap

# Employees Gender Pay Gap Dashboard  

This repository contains a Power BI dashboard analyzing the **gender pay gap** across the organization.  
It highlights overall employee counts, salary averages by gender, and pay gap variations across **departments** and **locations**.  

---

##  Objective  

The goal of this dashboard is to:  
- Measure the **average male vs. female salary**.  
- Quantify the **overall gender pay gap percentage**.  
- Compare pay gap variations across **departments** and **locations**.  
- Identify areas where the pay gap is most significant, whether favoring males or females.  

---

##  Dataset Summary  

- **Total Employees:** 869  
- **Average Male Salary:** $72K  
- **Average Female Salary:** $70K  
- **Overall Gender Pay Gap:** **2.47%** (favoring males)  

---

## Data Dictionary  

| **Field Name**       | **Description**                                               | **Example Values**   |
|-----------------------|---------------------------------------------------------------|----------------------|
| **Gender**            | Employee gender classification.                               | Male, Female         |
| **Department**        | Department to which the employee belongs.                     | HR, Legal, Sales, Engineering |
| **Location**          | Region/office where the employee is based.                    | Texas, Florida, Mississippi |
| **Salary**            | Annual salary of the employee.                                | $68,000, $72,000     |
| **AvgMaleSalary**     | Calculated average salary of males (per department/location). | $72K                 |
| **AvgFemaleSalary**   | Calculated average salary of females (per department/location). | $70K               |
| **GenderPayGap**      | % difference between male and female salaries.                | 2.47%, -6.22%        |

---

##  Data Source  

The dataset used in this dashboard was obtained from a **Power BI training/tutorial dataset** designed for practice and demonstration purposes.  

- **Type:** Sample HR/Employee dataset  
- **Format:** Excel file (imported into Power BI)  
- **Fields Included:** Employee ID, Gender, Department, Location, Salary    
  

---

##  Dashboard Insights  

### 1. Overall Pay Gap  
- **Average Male Salary:** $72K  
- **Average Female Salary:** $70K  
- **Pay Gap:** **2.47% in favor of males** (a relatively small but notable gap).  

---

### 2. Gender Pay Gap by Department  
- **Departments with Higher Male Advantage:**  
  - Human Resources: **12.84%**  
  - Legal: **9.29%**  
  - Accounting: **8.98%**  
  - Sales: **7.67%**  
  - Product & Sales: **6.75%**  
  - Business Development: **5.40%**  
  - Research & Development: **4.95%**  

- **Departments with Lower or Female Advantage:**  
  - Support: **0.72% (near equal)**  
  - Marketing: **-3.11% (female advantage)**  
  - Training: **-3.29% (female advantage)**  
  - Engineering: **-19.77% (strong female advantage)**  

 **Insight:**  
- HR and Legal show the **highest male pay advantage**.  
- Engineering shows a **significant female pay advantage (-19.77%)**.  

---

### 3. Gender Pay Gap by Location  
- **Mississippi:** **9.14% (male advantage)**  
- **Florida:** **2.24% (male advantage)**  
- **Texas:** **-0.67% (near equal, slight female advantage)**  
- **Carifonia:** **-6.08% (female advantage)**  
- **Los Angeles:** **-35.43% (large female advantage)**  

 **Insight:**  
- Mississippi has the **highest male advantage**.  
- Los Angeles shows a **major female pay advantage (-35.43%)**.  

---

##  Conclusion  

- The organization shows an **overall gender pay gap of 2.47%** in favor of males — relatively small compared to many industries.  
- **By Department:**  
  - Male pay advantage is strongest in **HR, Legal, and Accounting**.  
  - Female pay advantage is strongest in **Engineering (-19.77%)**.  
- **By Location:**  
  - Mississippi favors males the most (9.14%).  
  - Los Angeles shows the most significant **female advantage (-35.43%)**.  

 This indicates that while the overall pay gap is modest, **specific departments and regions** have notable disparities that could guide **pay equity initiatives**.  

---

##  Tools Used  

- **Power BI** → Data modeling & visualization  
- **Dataset** → Employee records (Gender, Region, Department, Salary)  

---

##  Next Steps  

- Analyze **pay gap trends over time** (yearly).  
- Compare pay gaps across **job levels (junior, senior, leadership)**.  
- Correlate pay gaps with **performance ratings** to detect bias.  
- Provide **recommendations for HR policies** to reduce disparities.  

---
