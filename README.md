> **Data Analytics | Data Integrity | Pandas Cleaning Pipeline**  
> Batch 2026 | Powered by DecodeLabs

---

## 📌 Project Overview

This project performs a complete **data cleaning and preparation pipeline** on a raw e-commerce orders dataset. The goal is to transform messy, unreliable data into a production-ready "Gold Standard" dataset before any analysis or modeling.

> *"Your analysis is only as good as your data."* — DecodeLabs

---

## 📁 Repository Structure

```
├── data_cleaning_pipeline.py     # Complete cleaning script (main)
├── Cleaned_Dataset.xlsx          # Output — production-ready dataset
├── data_cleaning_results.png     # Visualizations & audit charts
├── Dataset.xlsx                  # Raw input dataset (1200 records)
├── Report.pdf                    # Project report
└── README.md                     # This file
```

---

## 🔍 Issues Found & Fixed

| Change ID | Column | Issue | Fix Applied |
|---|---|---|---|
| CR001 | CouponCode | 309 null values (25.8%) | Filled with `'No Coupon'` — preserved all records |
| CR002 | All / OrderID | Checked for duplicates | `drop_duplicates()` — verified 0 duplicates |
| CR003 | Date | Mixed Excel serial format | Converted to ISO 8601 `YYYY-MM-DD` |
| CR004 | UnitPrice, TotalPrice | Floating point noise (29 rows) e.g. `769.3799999999999` | Rounded to 2 decimal places |
| CR005 | TotalPrice | Arithmetic consistency | Recalculated as `Quantity × UnitPrice` |
| CR006 | All text columns | Whitespace & inconsistent casing | `str.strip()` + `str.title()` applied |

---

## ✅ Verification Gate Results

The project enforces a strict 0% error policy before sign-off:

| Check | Before | After | Status |
|---|---|---|---|
| Duplicate OrderIDs | Unknown | **0** | ✅ PASS |
| Malformed Dates | Mixed format | **0** | ✅ PASS |
| Null Values | 309 | **0** | ✅ PASS |
| Float Precision Errors | 29 | **0** | ✅ PASS |
| TotalPrice Arithmetic Errors | Unknown | **0** | ✅ PASS |

---

## 📊 Visualizations

![Data Cleaning Results](data_cleaning_results.png)

---

## 📈 Before vs After

| Metric | Before | After |
|---|---|---|
| Total Rows | 1200 | **1200** (no data lost) |
| Missing Values | 309 | **0** |
| Float Precision Errors | 29+ | **0** |
| Date Format | Mixed/Serial | **YYYY-MM-DD** |
| Duplicate Rows | Unchecked | **0 confirmed** |

---

## 🛠️ Tech Stack

- Python 3
- pandas, numpy
- matplotlib, seaborn
- openpyxl

---

## 🚀 How to Run

```bash
pip install pandas matplotlib seaborn openpyxl
python data_cleaning_pipeline.py
```

---

## 📚 Key Concepts Demonstrated

- ✅ **Strategic Imputation** — filled nulls with meaningful values, no data deleted
- ✅ **Integrity Audit** — verified 0 duplicate IDs
- ✅ **Format Standardization** — ISO 8601 dates, 2dp precision, title case
- ✅ **Arithmetic Verification** — TotalPrice = Quantity × UnitPrice
- ✅ **Change Log** — full documentation of every transformation
- ✅ **Verification Gate** — 0% error rate on all critical fields
