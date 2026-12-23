# 🧼 Cleaning Store – Sales Analysis Dashboard (Excel)

An end-to-end data analysis project for a cleaning products store: cleaning the raw sales data with **Power Query**, analyzing revenue with **Pivot Tables**, and presenting the results in an interactive **Excel dashboard** with insights and recommendations.

📄 **[Read the full Insights Report (PDF)](https://drive.google.com/file/d/1pTzN-OuHmFQtG9MVgirYFZMbWYj8VAUN/view?usp=sharing)**

<img width="1280" height="720" alt="gif dashboard" src="https://github.com/user-attachments/assets/46473462-111a-427d-a34f-7bed35e3471e" />


---

## 📌 Objective

Analyze the store's **revenue** across five dimensions to understand where sales come from and where to focus:

- Monthly trend
- Sales channels
- Countries (Top 10 / Bottom 10)
- Products
- Distributors

---

## 🗂️ Data

| Item | Details |
|---|---|
| Period | 2012 |
| Rows | 107 transactions (each row = one transaction by one distributor) |
| Countries | 87 |
| Products | 11 |
| Sales channels | Direct, Online, Retail |
| Main columns | Distributor ID, Distributor Name, Country, Product Code, Product Name, Product Size, Sales Channel, Date Sold, Quantity, Unit Price, Revenue |

---

## 🧹 Data Cleaning (Power Query)

1. Removed duplicates and checked for missing values
2. Set the correct data types (dates, numbers, text)
3. Split Product into **Product Name** and **Product Size**
4. Added a **Month Name** column from Date Sold
5. Calculated **Revenue = Quantity × Unit Price**

IMAGE [<img width="1718" height="863" alt="Screenshot 2026-12-23 104659" src="https://github.com/user-attachments/assets/d0389758-ecf0-499f-a9dc-8a073ac6cc72" />
)

---

## 📊 Dashboard

**KPIs:**

<img width="806" height="165" alt="Screenshot 2026-12-21 145524" src="https://github.com/user-attachments/assets/cfc70c0c-1c4a-4b0f-a58a-c621a7cb89db" />


| Total Revenue | Units Sold | Transactions | AOV | Avg Selling Price |
|---|---|---|---|---|
| $82,543 | 11,376 | 107 | $771 | $7.26 |

**Charts:** Trend Line · Revenue vs Channels · Top 10 / Bottom 10 Countries · Revenue vs Products (Treemap) · Top 10 Distributors

**Slicers:** Sales Channel · Product · Country · Date (Months / Quarters)

---

## 💡 Key Insights

1. **June–August is the peak period:** 76% of transactions and 83% of revenue. August alone brings 40% of revenue. However, 5 months have no data (Mar, May, Sep, Oct, Nov), so seasonality cannot be confirmed.
2. **Online is the top channel** (46% of revenue), close to Retail (42%). Direct is the lowest (12%) with only 9 transactions.
   
<img width="394" height="263" alt="Screenshot 2026-12-21 145626" src="https://github.com/user-attachments/assets/ec8178fc-2c0b-417c-9f28-f80056843d59" />

4. **Two products drive 44% of revenue:** Super Soft Bulk 2L ($20,938) and Detafast Stain Remover 800ml ($15,885). Pure Soft Detergent 500ml is the lowest ($2,646).

<img width="501" height="273" alt="Screenshot 2026-12-21 145644" src="https://github.com/user-attachments/assets/e0e914d9-940a-48b8-a93e-72a9aeeb3f88" />

4. **Top 10 countries bring 30% of revenue**, while the Bottom 10 bring under 2%. Most countries (71 of 87) had only one transaction.

<img width="854" height="253" alt="Screenshot 2026-12-21 145554" src="https://github.com/user-attachments/assets/d083e59f-a2ac-4029-983e-285a8570944f" />

5. **Each of the 107 distributors has exactly one transaction**, so there are no repeat purchases in the data.

---


## ✅ Recommendations

- Prepare stock and distribution ahead of June–August, and complete the missing months' data before any seasonality decision.
- Focus on and support the Online channel; review why Direct has so few transactions.
- Keep the large-size products (2L, 800ml, 1L) well stocked; review the weakest products.
- Grow the number of transactions in the Top 10 countries; investigate low revenue in the Bottom 10.
- Reach out to the top distributors to encourage repeat purchases.
  
---

## 🛠️ Tools

Microsoft Excel · Power Query · Pivot Tables · Pivot Charts · Slicers
