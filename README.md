# Customer-Data-Analysis
# Customer Data Analysis & Shopping Behavior Insights (2021–2023)

## 📌 Project Overview
This project (**PRDA – 05: Customer Data Analysis**) explores retail transaction data across **10 shopping malls** between **2021 and 2023** to uncover customer demographics, purchasing patterns, product category performance, and payment preferences. Using **Microsoft Power BI**, an interactive multi-page dashboard was built to answer 10 core business questions and translate raw transactional records into actionable retail strategies.

---

## 📊 Dataset Summary
* **Total Transactions / Customers Analyzed:** 50,000 (50K)
* **Total Revenue Generated:** 126.06M TL
* **Time Period:** 2021 – 2023
* **Locations:** 10 Shopping Malls
* **Key Columns & Engineered Fields:**
  * `invoice_no` & `invoice_date` — Transaction identifiers and purchase timestamps
  * `customer_id`, `gender`, & `age` (`Age_Group`) — Customer demographics segmented into five age brackets (`Under 25`, `25-35`, `36-45`, `46-55`, `56+`)
  * `category`, `quantity`, & `price` — Product categories, units purchased, and unit pricing
  * `Revenue Total` — Calculated measure (`quantity * price`)
  * `payment_method` — Mode of payment (`Cash`, `Credit Card`, `Debit Card`)
  * `shopping_mall` — Store location

---

## 🔍 Business Questions & Key Insights

### 1. Gender-Based Shopping Distribution & Revenue (Q1 – Q3)
* **Shopping Distribution (Q1):** Female shoppers account for **59.69% (30K)** of total transactions, while Male shoppers represent **40.31% (20K)**—roughly a **1.5x** higher transaction volume among females.
* **Products Sold (Q2):** Female customers purchased significantly more product units (**~90K units**) compared to Male customers (**~60K units**).
* **Revenue Contribution (Q3):** Female buyers generated **75.27M TL (59.71%)** of total revenue, outpacing Male buyers at **50.79M TL (40.29%)**.

### 2. Age Group Demographics & Purchasing Power (Q5 – Q7)
* **Customer Distribution (Q5):** The `56+` segment forms the largest customer group at **26.89% (13K)**, followed by `25-35` (**20.92%, 10K**), `36-45` (**19.60%, 10K**), `46-55` (**18.93%, 9K**), and `Under 25` (**13.67%, 7K**).
* **Units Sold by Age (Q6):** The `56+` age group leads unit volume with **40K units**, followed by `25-35` (**32K**), `36-45` (**30K**), `46-55` (**28K**), and `Under 25` (**20K**).
* **Revenue by Age (Q7):** Total revenue (**126.06M TL**) is led by `56+` (**33.66M TL / 26.70%**) and `25-35` (**26.57M TL / 21.08%**), while `Under 25` contributes **16.59M TL (13.16%)**.

### 3. Product Category Performance (Q4 & Q8)
* **Category Distribution Across Age Groups (Q4):** **Clothing** leads all categories by a wide margin (**~17K transactions**), followed by **Cosmetics** and **Food & Beverage**, with core volume driven by `56+`, `25-35`, and `36-45` shoppers.
* **Category Revenue (Q8):** **Clothing**, **Shoes**, and **Technology** generate the overwhelming majority of total revenue. While **Clothing** dominates both volume and revenue, **Shoes** and **Technology** yield high revenue despite fewer transactions due to higher unit prices.

### 4. Payment Method Analysis (Q9 & Q10)
* **Payment Distribution (Q10):** **Cash** is the single most preferred payment mode at **44.61% (22K)**, followed by **Credit Card** at **35.08% (18K)** and **Debit Card** at **20.32% (10K)** (cards represent over **55%** combined).
* **Cross-Column Relation (Q9):** Both Female and Male shoppers follow the exact same payment preference hierarchy (**Cash > Credit Card > Debit Card**), with higher female transaction volume across every method.

---

## 💡 Strategic Recommendations
1. **Prioritize Core Demographic Segments:** Focus seasonal promotions and loyalty rewards on **Female** shoppers and the **56+ / 25–35** age groups, which drive the bulk of volume and revenue.
2. **Protect<img width="1098" height="721" alt="Customer-2" src="https://github.com/user-attachments/assets/43e64b6c-2c38-4c3b-b7f2-449b753ad723" />
<img width="1103" height="723" alt="Customer-1" src="https://github.com/user-attachments/assets/17ded19f-d815-4779-b571-d3912b047741" />
