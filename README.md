# 📱 MOBILYTICS — Mobile Sales & Performance Analytics Dashboard

An interactive **Power BI** dashboard built to analyze mobile sales performance, customer ratings, payment method trends, and year-over-year (YoY) growth from **2021 to 2024**.

---

## 📊 Dashboard Preview

![MOBILYTICS Dashboard Overview](dashboard_page1.png)
*(Replace `dashboard_page1.png` with your actual uploaded screenshot filename)*

---

## 🎯 Key KPIs Tracked
- **Total Sales:** `769.20M` (2021–2024 combined)
- **Total Quantity:** `19K` units sold
- **Transactions:** `4K` total orders
- **Average Order Value:** `40.11K`
- **Dynamic YoY Sales %:** Automatic year-over-year percentage change displayed as a reference label inside the `Total Sales` KPI card

---

## 📅 Year-over-Year (YoY) Sales Summary
| Year | Total Sales | YoY Sales % |
|------|-------------|-------------|
| **2021** | `58.82M` | `--` *(Base year — no 2020 data)* |
| **2022** | `261.99M` | `+345.44%` |
| **2023** | `253.31M` | `-3.31%` |
| **2024** | `195.09M` | `-22.99%` |

---

## 🔍 Visuals & Features Included
- **Interactive Slicers:** Filter by `Mobile Model`, `Payment Method`, `Brand`, `Year`, and `Month` (plus a **Clear all slicers** button)
- **Total Sales by City:** Geographic bubble map across India
- **Dynamic Units Sold by Day:** Trend analysis of daily unit sales
- **Total Sales by Mobile Model:** Bar chart comparing top-performing models
- **Transactions by Payment Method:** Pie chart breaking down `UPI`, `Credit Card`, `Debit Card`, and `Cash`
- **Customer Ratings:** Funnel chart showing rating distribution (1 to 5 stars)
- **Total Sales by Day Name:** Day-of-week sales comparison
- **Brand Summary Table:** Detailed breakdown of `Total Sales`, `Total Quantity`, and `Transactions` by brand

---

## 🧮 Key DAX Measures

```dax
// Previous Year Sales (handles non-contiguous date gaps)
PY Sales =
VAR CurrentYear = MAX('Sheet1'[Date].[Year])
RETURN
CALCULATE(
    [Total Sales],
    REMOVEFILTERS('Sheet1'[Date]),
    'Sheet1'[Date].[Year] = CurrentYear - 1
)

// Year-over-Year Sales %
YoY Sales % =
DIVIDE([Total Sales] - [PY Sales], [PY Sales], BLANK())
