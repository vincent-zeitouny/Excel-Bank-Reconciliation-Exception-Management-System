# 🏦 Excel Bank Reconciliation & Exception Management System

A professional **Microsoft Excel Bank Reconciliation System** designed to compare bank statement transactions with a company's accounting ledger, automatically identify differences, and provide a clear reconciliation dashboard.

This project demonstrates how Excel can be used to automate a common accounting and financial-control process while providing useful information for management and business analysis.

---

## 📌 Project Overview

Bank reconciliation ensures that transactions recorded by a company match the transactions appearing on its bank statement.

Instead of manually comparing every transaction, this Excel system automatically analyzes the **Bank Statement** and **Company Ledger** and classifies transactions based on their reconciliation status.

The system can identify:

* ✅ Matched transactions
* 🔴 Missing transactions in the company ledger
* 🔴 Missing transactions in the bank statement
* 🟡 Amount differences
* 💳 Outstanding payments
* 🏦 Bank charges not yet recorded
* 💰 Interest income not yet recorded

---

## 📊 Dashboard

The management dashboard provides a quick overview of the reconciliation process.

Key indicators include:

* Matched Transactions
* Number of Exceptions
* Bank Net Movement
* Ledger Net Movement
* Reconciliation Percentage
* Missing Ledger Transactions
* Missing Bank Transactions
* Amount Differences
* Final Reconciliation Status

The dashboard also provides suggested actions for exceptions that require investigation.

---

## 📂 Workbook Structure

### 1. Dashboard

Provides management with a visual summary of the reconciliation process, important KPIs, exceptions, and reconciliation status.

### 2. Bank Statement

Contains transactions recorded by the bank, including:

`Date | Reference | Description | Debit | Credit | Amount | Match Status | Ledger Date | Difference`

Each transaction is automatically compared with the company ledger.

### 3. Company Ledger

Contains transactions recorded in the company's accounting records.

The system compares these transactions against the bank statement to identify missing or incorrect entries.

### 4. Reconciliation

Provides the detailed reconciliation workpaper.

It calculates:

**Bank Net Movement → Ledger Net Movement → Raw Difference → Reconciliation Adjustments → Adjusted Difference**

When all identified differences are properly explained, the adjusted difference should equal:

**$0.00 — RECONCILED ✅**

### 5. Settings

Allows basic information to be configured, including:

* Company Name
* Bank Name
* Bank Account
* Reconciliation Date
* Reconciliation Tolerance

---

## 🔍 Exception Management

The system automatically categorizes transactions into different statuses.

### ✅ Matched

The transaction exists in both the bank statement and company ledger with the correct reference and amount.

### 🔴 Missing in Ledger

The transaction exists on the bank statement but has not been recorded in the company's accounting records.

Example:

`Bank Charge: -$35`

The accountant should investigate the transaction and record it in the ledger when appropriate.

### 🔴 Missing in Bank

The transaction exists in the company ledger but has not yet appeared on the bank statement.

This may represent an **outstanding payment or deposit**.

### 🟡 Amount Difference

The same transaction reference exists in both records, but the amounts are different.

Example:

`Bank Statement: $960`

`Company Ledger: $950`

`Difference: $10`

This transaction should be investigated and corrected.

---

## 🛠️ Excel Skills Demonstrated

This project demonstrates practical use of:

* Excel formulas
* `IF`
* `COUNTIF`
* `SUMIF`
* Automated matching logic
* Conditional formatting
* Excel Tables
* Financial calculations
* Exception management
* Data organization
* KPI reporting
* Charts and visualization
* Dashboard design
* Bank reconciliation logic

---

## 💼 Business Value

This system can help accounting and finance teams:

* Reduce manual reconciliation work
* Identify discrepancies faster
* Detect missing transactions
* Track outstanding payments
* Improve financial accuracy
* Strengthen internal controls
* Provide management with clear reconciliation KPIs
* Make financial reviews more efficient

---

## 🎯 Project Purpose

I developed this project as part of my **Excel, Business Analysis, Finance, and Data Analytics portfolio**.

The objective was not only to create an Excel dashboard, but to demonstrate how Excel can be used to **automate a real business process, identify exceptions, analyze financial information, and transform transaction data into useful management insights**.

---

## 🚀 Future Improvements

Future versions could include:

* Power Query integration
* Automatic bank statement imports
* Advanced transaction matching
* Date-tolerance matching
* Multi-bank account support
* Monthly reconciliation history
* Additional management KPIs
* Automated reconciliation reports
* Power BI integration

---

## 👤 Author

**Vincent Zeitouny**

Business Analysis | MIS | Excel | Data Analytics | Finance | FinTech

