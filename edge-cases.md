# RupeeRadar Edge Cases & Corner Scenarios

This document outlines key edge cases, potential bugs, and data anomalies we must handle during implementation to ensure RupeeRadar is robust and accurate.

---

## 1. CSV Parsing & Data Anomalies

### A. Non-Standard Headers & Formats
- **Scenario**: Different banks name columns differently (e.g., "Narration" vs "Transaction Details" vs "Description").
- **Solution**: Auto-detect using lists of synonyms. If auto-detection fails, trigger the **Column Mapping Modal** so the user can manually map fields.
- **Scenario**: Leading or trailing metadata rows (e.g., account number, branch details, address, or blank rows at the top of the CSV).
- **Solution**: Skip rows until a row matching standard headers is detected, rather than assuming headers are on line 1.

### B. Debit/Credit Representation
- **Scenario**: Banks represent transaction direction differently:
  - Single "Amount" column with negative numbers for debits and positive for credits.
  - Single "Amount" column with a separate "Type" column (e.g., "DR" / "CR" or "Withdrawal" / "Deposit").
  - Two separate columns: "Debit" (or "Withdrawal") and "Credit" (or "Deposit").
- **Solution**: The parser must detect the representation and normalize all entries into a unified structure: `{ amount: float, isDebit: boolean }`.

### C. Commas in Descriptions
- **Scenario**: Descriptions containing commas (e.g., `"POS SWIGGY, BANGALORE"`) breaking basic `line.split(',')` parsers.
- **Solution**: Use a proper regex-based or quote-aware CSV parser that respects double quotes.

---

## 2. Cleaning & Categorization Logic

### A. Substring Collisions & Rule Ordering
- **Scenario**: Substring matches colliding (e.g., `Amazon Prime` is a subscription, but `Amazon` is shopping. `HDFC Loan EMI` is an EMI, but `HDFC Credit Card` is credit card payment/bills).
- **Solution**: Order regex rules by specificity. Check for specialized sub-brands (`Amazon Prime`) before generic brands (`Amazon`).

### B. Self-Transfers & Transfers to Friends
- **Scenario**: Moving money between own accounts (e.g., `Transfer to ICICI`) or sending money to a friend via UPI. These are not true expenses/income.
- **Solution**: Categorize transfers containing keywords like `Self`, `Transfer to`, `From Self` as "Transfers/Other" and exclude them from essential income/expense metrics if requested, or provide a toggle to filter them.

### C. Multi-word & Case Variations
- **Scenario**: Variations in naming: `Swiggy`, `SWIGGY INDIA`, `Zomato Pvt Ltd`, `zomato`.
- **Solution**: Convert all description strings to lowercase, strip trailing/leading spaces, and run case-insensitive regex checks.

---

## 3. Recurring Transaction Detection

### A. Date Drift & Weekends
- **Scenario**: A subscription is charged on a different date each month because the billing date falls on a weekend (e.g., 28th Jan, 1st Mar).
- **Solution**: Allow a date tolerance of ±5 days around the monthly cycle (25 to 35 days).

### B. Minor Price Variances
- **Scenario**: Recurring bills with slight price changes (e.g., electricity bills, or mobile recharges changing slightly).
- **Solution**: Match recurring transactions using a combination of name similarity (Jaccard distance or keyword overlap) and frequency, allowing an amount variance of up to 10% for utilities. For fixed subscriptions (Netflix, Spotify), require a variance < 1%.

---

## 4. Browser & UI Performance

### A. Large Statement Volumes
- **Scenario**: A user uploads a statement with 5,000+ entries, causing the browser UI to freeze while rendering.
- **Solution**: Render tables with pagination (e.g., 50 items per page) and debounced search fields (delay of 300ms) to keep UI responses fluid.

### B. LocalStorage Quota
- **Scenario**: `localStorage` reaches its 5MB limit when saving categorization overrides (extremely unlikely for simple strings but possible).
- **Solution**: Wrap save operations in a `try-catch` block. If storage is full, notify the user or prune oldest overrides.
