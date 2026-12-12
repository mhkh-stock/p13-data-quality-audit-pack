# P13 — Data Quality Audit Pack: Full Documentation

I am Muhammad Hashir. I built this project as a sample delivery for a service I offer small businesses: I audit one of their data files, list every defect I find, fix what can be fixed honestly, flag what only they can answer, and leave them checks that catch the same errors on the next file.

This document explains the whole project in order. It covers the problem, the data, the build, the audit rules, the checks, and the limits. Every number in this document comes from the code or the sample data in this repo. I checked each number before writing it.

One warning first. The shop in this sample, "Al-Noor Traders, Lahore", is fictional. The orders file is SAMPLE data. I generated it with a script in this repo, and I planted 300 defects in it on purpose. No real customer, email, or payment is involved. The audit method is the real product here. The planted defects exist so the audit can be proved: the audit script never reads the list of planted defects, and it still finds all 300.

## 1. Overview

This project takes one orders file and answers one question about it: can this file be trusted, and if not, exactly what is wrong with it?

The input is one CSV file of orders. The sample file has 1,524 rows. That is 1,500 orders plus 24 exact duplicate copies. The file claims to cover January to June 2026.

The project delivers five things:

- A defect register. One row per defect. There are 300 defects on 300 different orders.
- A fixed file. It has 1,500 rows. The duplicate copies are dropped. Every row carries an `audit_flag` saying what was changed or what still needs the client.
- A findings report in Markdown, with the verdict, the headline numbers, and three findings with their consequences.
- An Excel workbook with three sheets: Audit Summary, Defect Register, and Fixed Data. The summary numbers are live formulas, not typed values.
- Ten SQL checks the client keeps. They run on the next file and return the bad rows.

The core rule of the project is simple. I fix only what the data itself can prove. A duplicate copy can be dropped. A wrong total can be recomputed. A category can be reset from the product master. But a missing email, a zero price, a future date, and an unknown product code need the client's own knowledge. Those I flag. I never invent them. A fixed file that guesses is worse than a flagged one.

Of the 300 defects, 169 are fixed in the file and 131 are flagged for the client. That split is the whole character of the delivery.

The tools are plain on purpose:

- Python 3.12. The audit itself uses only the standard library. No pandas.
- SQLite for the database copy of the raw file, the fixed file, the product master, and the register.
- openpyxl 3.1.2, pinned in `requirements.txt`, for the Excel workbook.
- SQL for the 10 checks the client keeps.

There is no server and no paid service in this project.

## 2. Business problem

A shop reports sales, files tax, and orders stock from its orders file. If that file is dirty, every one of those decisions is wrong, and wrong with confidence, because the file still adds up.

The usual failure is quiet. An order entered twice inflates sales. A total typed by hand disagrees with quantity times price. Emails are blank, so customers cannot be contacted. A product code does not exist in the master, so nobody knows what was sold. None of this shows up when the owner looks at the grand total.

The business question behind this project is:

> "Is my data trustworthy — and what exactly is wrong with it?"

That gave me five requirements for the build:

1. **Every defect named, by row.** Not "the data is messy", but a register: this order, this column, this defect, this severity.
2. **Severity, so the client knows what to fix first.** A duplicate order and a blank city are not the same size of problem.
3. **Fix what is provable, flag the rest.** The fixed file must never contain a value I guessed.
4. **Money reconciled to the rupee.** The client should see exactly how much the raw file overstated sales, and why.
5. **Checks the client keeps.** The same errors will come back on the next file. The client needs a way to catch them without me.

## 3. What it delivers

The main deliverable is `outputs/data_quality_audit_SAMPLE.xlsx`. It is in this repo. It has three sheets:

- **Audit Summary.** Ten KPIs, a defects-by-type table with shares, column quality scores, and a native bar chart of defects by type. Every number on this sheet is a live formula over the other two sheets. Change a row and the summary re-runs.
- **Defect Register.** All 300 defects, with filters and a frozen header row.
- **Fixed Data.** All 1,500 fixed orders, with the `audit_flag` column.

The headline numbers, all recomputed from the files:

- 1,524 rows received, 1,500 unique orders.
- 300 orders carry at least one defect. That is 20.0% of orders. 1,200 orders are clean.
- 300 defects in total: 85 Critical, 105 High, 110 Medium.
- Raw total PKR 17,588,070. Fixed total PKR 17,350,640.
- The raw file overstates sales by PKR 237,430, which is 1.3% of the raw total. Duplicate rows account for PKR 212,830 of it. Wrong totals account for PKR 24,600.
- The fixed file has 276 rows with a flag and 1,224 rows marked OK. Section 7 explains why 1,224 is not the same count as the 1,200 clean orders.
- 169 defects fixed, 131 flagged for the client.

The other outputs support the workbook:

- `outputs/audit_report.md` is the findings report a client reads first: verdict, headline table, defects by type, three findings, column scores, and the fixed-versus-flagged split.
- `outputs/defect_register.csv` is the register as a plain file, one row per defect, IDs DQ-0001 to DQ-0300.
- `outputs/audit_summary.json` is the same summary in machine-readable form: counts by type, by severity, and by column.
- `data/processed/orders_FIXED.csv` is the fixed file as a plain CSV, for use in any system.
- `sql/dq_checks.sql` holds the 10 SQL checks the client keeps.

**Checks.** `src/checks.py` runs 70 checks over the CSV files, the database, the SQL, the workbook, and the report. All 70 pass on the sample. Section 9 lists what they cover.

**Package note.** `PACKAGE-NOTE.md` describes how I sell this as a service, with three tiers. That file is about the offer, not the build, so I only mention it here and in the file list.

What this project does not deliver is just as clear. It does not clean a file silently. It does not invent missing values. It does not fix the client's process by itself, although the report names the process fixes. Section 12 covers the limits in full.

## 4. Data

The input file is `data/raw/orders_SAMPLE.csv`. It is in this repo. It holds 1,524 SAMPLE rows for the fictional shop Al-Noor Traders. The orders are dated January to June 2026, with the defects described below pushing a few dates outside that window.

I generated the file with `src/generate_data.py`. The script uses seed 20261109. Re-running it reproduces the identical CSV and the identical defect manifest. Anyone can regenerate the data and get the same numbers I report here. I verified that: a clean rebuild produced byte-identical copies of the raw CSV, the manifest, the register, the summary JSON, the fixed CSV, and the report.

The generator works in two steps. First it builds 1,500 clean orders. Order IDs run from ANT-10001 to ANT-11500. Each order picks one of 41 products, a quantity from 1 to 12, a customer, a payment method, and a city. The total is quantity times unit price. Dates fall between 5 January and 30 June 2026.

Then it plants 300 defects. The defects sit on disjoint rows: no order carries two planted defects, and the 24 duplicated orders carry no other defect. That is deliberate. It makes every count verifiable exactly. A real file will have rows with several defects at once, and the register handles that, because it holds one row per defect, not one row per order.

The planted counts are written to `data/raw/defect_manifest.json`, with the order IDs for each type. The audit script never reads that file. Only the checks script reads it, to prove the audit found what was planted. I also compared the register against the manifest order by order for this document. All 12 types match exactly, ID for ID.

The CSV has 12 columns:

| Column | Meaning |
|---|---|
| `order_id` | Order key, ANT-10001 to ANT-11500. Must be unique. |
| `order_date` | Order date. Should be ISO `YYYY-MM-DD`, inside Jan–Jun 2026. |
| `customer_name` | Customer's name. |
| `customer_email` | Customer's email. Blank means the customer is unreachable. |
| `product_code` | Product code. Must exist in the product master. |
| `product_name` | Product name as written on the order. |
| `category` | Category. Must match the master's category for that code. |
| `quantity` | Quantity ordered. Must be above zero. |
| `unit_price` | Unit price in PKR. Must be above zero. |
| `total_amount` | Order total in PKR. Must equal quantity × unit price. |
| `payment_method` | One of Cash on Delivery, Bank Transfer, JazzCash, Easypaisa, Card. |
| `city` | Delivery city. One of six cities in the sample. |

The reference data is a product master of 41 products across 6 categories: Grocery, Electronics, Home & Kitchen, Clothing, Stationery, and Personal Care. Each product has a code, a name, a category, and a price. The master lives inside the scripts, as section 6 explains. On a real order, the client supplies their own master.

The fixed file, `data/processed/orders_FIXED.csv`, has the same 12 columns plus `audit_flag`. It has 1,500 rows. One honest detail about this file: as committed, the `audit_flag` column appears twice in the header, so the file has 14 fields per row, and the two flag values on each row are identical. This comes from `src/fix_data.py`, which builds the field list from the first row's keys after the flag has already been added to that row, then appends the flag name again. The scripts that read the fixed file read it by column name, so the workbook and the database each get one flag column and every number is unaffected. I state it here because a client opening the CSV will see it. Section 12 repeats it.

`data/README.md` holds the data dictionary and the known quirks of the sample. This section repeats the essentials so the document stands alone.

For a real client, I replace the sample CSV with their file in the same columns, and I replace the product master with theirs. The audit, fix, report, and workbook steps then run the same way. The checks script's expected values are the sample's numbers and must be updated, as sections 9 and 12 explain.

## 5. Architecture / pipeline

The pipeline has six small scripts. Each one does one job.

```text
src/generate_data.py ──▶ data/raw/orders_SAMPLE.csv
        (seed 20261109)  data/raw/defect_manifest.json
                                  │
                                  ▼
src/audit.py ───────────▶ outputs/defect_register.csv
                          outputs/audit_summary.json
                                  │
                                  ▼
src/fix_data.py ────────▶ data/processed/orders_FIXED.csv
                                  │
                                  ▼
src/build_sqlite.py ────▶ data/processed/orders.db   (local only)
                                  │
                                  ▼
src/analyze.py ─────────▶ outputs/audit_report.md
src/build_workbook.py ──▶ outputs/data_quality_audit_SAMPLE.xlsx
src/checks.py ──────────▶ 70 pass/fail checks over all of it
```

**Step 1: generate.** `src/generate_data.py` writes the SAMPLE file and the defect manifest. It is only needed to reproduce the sample. It is never run on a real client file.

**Step 2: audit.** `src/audit.py` reads the raw CSV cold. It does not read the manifest. It checks every row against the audit rules in section 7 and writes the defect register and the summary JSON. It prints the defect count by type and by severity.

**Step 3: fix.** `src/fix_data.py` reads the raw file and the register. It drops the later copy of each duplicate, applies the documented fixes, and writes the fixed file with its `audit_flag` column. It prints how many rows carry flags.

**Step 4: load.** `src/build_sqlite.py` builds the SQLite database from `sql/schema.sql` and loads the raw rows, the fixed rows, the product master, and the register. It prints the four table counts. The database file is not in this repo. It is rebuilt by this step. Section 6 explains the design.

**Step 5: report and workbook.** `src/analyze.py` regenerates the Markdown report from the summary JSON and the two CSV files. `src/build_workbook.py` builds the Excel workbook from the register and the fixed file, with live formulas on the summary sheet.

**Step 6: check.** `src/checks.py` recomputes the expected values from the files themselves and exits with a failure code if any check fails. Section 9 gives the details.

One design point runs through the pipeline. The register is the single source of truth for what was wrong. The fix step reads the register to decide what to change. The workbook reads the register. The summary JSON is counted from the register. If the audit changes, everything downstream changes with it.

There are honest exceptions, and I name them here rather than bury them. Some sentences in the report are written for the sample: the shop name, the audit date, the "90 email addresses" line, and the fixed-versus-flagged counts in the closing section are text in `src/analyze.py`, even though the tables above them are recomputed. The workbook title and dates are likewise written into `src/build_workbook.py`. On a real order I update those lines to the client's facts. Section 12 repeats this.

## 6. Database design

The database is a SQLite file, `data/processed/orders.db`. It is built by `src/build_sqlite.py` from `sql/schema.sql`. It is not committed to this repo, and `.gitignore` excludes database files on purpose. A fresh clone rebuilds it in one step from the committed CSV files and scripts. I confirmed the database file is absent from the repo on GitHub and present only locally.

The schema is star-lite: one reference table, the register, and the file before and after the audit.

| Table | Rows | Key | What it holds |
|---|---:|---|---|
| `raw_orders` | 1,524 | none | The file exactly as received, duplicates included. |
| `fixed_orders` | 1,500 | `order_id` primary key | The file after the fixes, with `audit_flag`. |
| `product_master` | 41 | `product_code` primary key | The client's reference list: code, name, category, price. |
| `defect_register` | 300 | `defect_id` primary key | One row per defect found. |

Design choices worth stating:

- **`raw_orders` has no primary key.** That is deliberate. The raw file contains duplicate order IDs, and the table must hold the file as received, defects and all. A key would reject the very rows the audit exists to find.
- **`fixed_orders` has `order_id` as primary key.** After the audit, order IDs are unique. The key proves it every time the database is built.
- **The register's column for the affected field is named `column_name` in the database and `column` in the CSV.** The values are the same. The database name avoids a reserved-word clash.
- **There are no foreign keys.** The register's `order_id` refers to orders, and orders refer to the product master, but the schema does not enforce those links. The orphan product codes are exactly rows that would break a foreign key, and they must be storable so they can be reported. The joins in the SQL checks do the linking instead.
- **Money and quantity columns are integers.** Prices and totals in this sample are whole rupees. The CSV values are inserted as text and SQLite's type affinity converts them to integers, which the checks confirm by summing the fixed total from the database.

The product master itself is duplicated in the code, and I should state that plainly. The full master sits in `src/generate_data.py`, where the sample is built. A second copy sits in `src/audit.py`, because the audit must not import the generator: on a real order the master comes from the client, not from the script that made demo data. A third, category-only copy sits in `src/fix_data.py`. The database load imports the master from `src/audit.py`, so the audit and the database always agree. The risk is drift between the copies if a product changes. On a real order there is one client master file, and this duplication goes away.

## 7. Transformation & analysis logic

This section lists every audit rule, every severity, and every fix, so the logic can be checked against the data.

### The 12 defect types

The audit checks each row once. A duplicate copy is skipped after the duplicate itself is recorded, so a defect on a duplicated order is counted once, not twice. The register is then sorted by order ID and defect type, and IDs DQ-0001 to DQ-0300 are assigned in that order.

| Defect type | Column | Count | Severity | Rule | Fix |
|---|---|---:|---|---|---|
| `missing_email` | customer_email | 63 | High | Email is blank | Left blank, flagged |
| `missing_city` | city | 41 | Medium | City is blank | Set to "Unknown" |
| `nonstandard_payment` | payment_method | 38 | Medium | Not one of the 5 canonical values | Standardised to the canonical name |
| `category_mismatch` | category | 31 | Medium | Disagrees with the master for that code | Reset to the master's category |
| `invalid_email` | customer_email | 27 | High | Fails the email pattern | Left as-is, flagged |
| `duplicate_order_id` | order_id | 24 | Critical | Order ID appears more than once | Later copy dropped |
| `orphan_product_code` | product_code | 22 | Critical | Code not in the product master | Left as-is, flagged |
| `total_mismatch` | total_amount | 18 | Critical | Total ≠ quantity × unit price | Total recomputed |
| `negative_quantity` | quantity | 12 | Critical | Quantity is zero or below | Absolute value, total recomputed |
| `future_date` | order_date | 10 | High | Date after 30 June 2026 | Left as-is, flagged |
| `zero_unit_price` | unit_price | 9 | Critical | Unit price is 0 | Left at 0, flagged |
| `malformed_date` | order_date | 5 | High | Date in DD/MM/YYYY, not ISO | Re-parsed to ISO |

The counts sum to 300. The severities sum to 85 Critical, 105 High, and 110 Medium.

Severity follows one idea: what breaks if nobody acts. Critical defects corrupt money or identity: duplicates double-count sales, wrong totals misstate money, negative quantities and zero prices are impossible sales, orphan codes mean nobody knows what was sold. High defects break contact or period reporting: blank and invalid emails, dates outside the window or in the wrong format. Medium defects break grouping: blank cities, wrong categories, and payment names written seven different ways — cash, Cash, CASH, cod, COD, bank, and jazzcash.

### Rules inside the rules

Three details of the audit logic matter:

- **The total check only runs when its inputs are sane.** If quantity is negative, the row is flagged for quantity and not also for total mismatch. One root cause, one register row. Without this guard, the 12 negative-quantity rows would double-count as money errors.
- **The email pattern is a simple shape check.** It requires text, an @, text, a dot, and text, with no spaces. It catches the planted damage: a missing @, a missing domain, a missing suffix. It does not prove an address exists.
- **The file's last date, 30 June 2026, is a constant in the audit script.** A date after it is a future-date defect. On a real order I set that constant to the client's stated window.

### Fixed versus flagged

The fix step reads the register and applies exactly the fix written in each register row:

- **Fixed, 169 defects:** duplicates dropped (24), cities set to "Unknown" (41), payments standardised (38), categories reset (31), totals recomputed (18), negative quantities made positive with totals recomputed (12), malformed dates re-parsed to ISO (5).
- **Flagged, 131 defects:** missing emails (63), invalid emails (27), orphan codes (22), future dates (10), zero prices (9). The original value stays in the file. The `audit_flag` says what needs the client.

Payment standardisation uses a fixed map of the seven variants found in this file: the cash and cod spellings become Cash on Delivery, bank becomes Bank Transfer, and jazzcash becomes JazzCash. After the fix, the fixed file holds only the 5 canonical payment values. Bank Transfer is the most common in the raw file, 318 of 1,524 rows.

### The money reconciliation

The raw total is PKR 17,588,070. The fixed total is PKR 17,350,640. The difference, PKR 237,430, splits into two parts. The 24 dropped duplicate rows sum to PKR 212,830. The remaining PKR 24,600 is the wrong-total correction: the 18 planted totals were each raised by 150, 500, 1,000, or 2,500 rupees. The report script computes this split from the files, and the checks assert both parts. After the fix, every row in the fixed file totals quantity times unit price, including the 9 zero-price rows, which total zero.

### Column quality scores

A column's quality score is 100 × (1 − defects in that column ÷ rows received). The denominator is the 1,524 rows received, not the 1,500 orders.

| Column | Defects | Quality |
|---|---:|---:|
| customer_email | 90 | 94.1% |
| city | 41 | 97.3% |
| payment_method | 38 | 97.5% |
| category | 31 | 98.0% |
| order_id | 24 | 98.4% |
| product_code | 22 | 98.6% |
| total_amount | 18 | 98.8% |
| order_date | 15 | 99.0% |
| quantity | 12 | 99.2% |
| unit_price | 9 | 99.4% |

The email column is the only one below 97%. The workbook's score table lists all 12 columns, including `customer_name` and `product_name` at 100%, because no defect type checks them. The report's table lists only the 10 columns that have defects. Both use the same formula.

### Why 1,224 OK rows is not 1,200 clean orders

This is the one count that confuses people, so the workbook labels it carefully. There are 1,200 clean orders with no defect at all. The fixed file has 1,224 rows marked OK. The difference is the 24 duplicated orders. The duplicate is a defect, but the kept first copy needed no change in the fixed file, so it carries no flag. 1,200 clean plus 24 kept first copies equals 1,224. The other 276 rows carry a flag: 145 rows where a fix was applied, and 131 rows flagged for the client. The checks assert this split exactly.

### The 10 SQL checks

`sql/dq_checks.sql` holds 10 queries, DQ-01 to DQ-10. Each returns the bad rows, so a clean file returns zero rows from every query. On the sample's raw table they return 24, 63, 27, 41, 12, 9, 18, 15, 22, and 31 rows.

Ten queries cover 12 defect types, and the mapping is worth stating. DQ-08 returns future and malformed dates together, 10 plus 5 equals 15 rows, because both are dates outside the stated window or form. There is no SQL check for non-standard payment values. The Python audit catches those 38, but a client running only the SQL on the next file would not. Section 12 states this as a limit.

## 8. Outputs

The project produces six output files, plus the fixed file and the local database.

**`outputs/data_quality_audit_SAMPLE.xlsx`** — the deliverable. Three sheets: Audit Summary, Defect Register with 300 rows, Fixed Data with 1,500 rows. In the repo copy it is 138,754 bytes. The summary's 10 KPIs, the by-type table, and the column scores are all live formulas: COUNTIF and COUNTIFS over the register, SUM over the fixed totals, and a SUMPRODUCT distinct count for orders with a defect. There is one native bar chart of defects by type. The formulas use only functions Excel and LibreOffice both calculate. The workbook carries formulas, not cached values, so it must be opened in Excel, LibreOffice, or Google Sheets to show its numbers. A reader that does not calculate formulas shows blanks.

**`outputs/audit_report.md`** — the findings report. Verdict, headline table, defects by type with severities and fixes, three findings, column scores, the fixed-versus-flagged split, and how to use the pack on a real file. The tables are recomputed by `src/analyze.py`. Some narrative lines are sample text, as section 5 states.

**`outputs/defect_register.csv`** — the register as a file. 300 rows, 7 columns: defect_id, order_id, column, defect_type, severity, detail, fix_applied. The detail column states the evidence, for example the actual total against quantity times price.

**`outputs/audit_summary.json`** — rows received, unique orders, total defects, affected and clean orders, and counts by type, severity, and column. This is what the report script reads.

**`data/processed/orders_FIXED.csv`** — the fixed file. 1,500 rows, the original 12 columns plus `audit_flag`, with the duplicated flag column noted in section 4. 276 rows carry a flag, 1,224 are OK.

**`data/processed/orders.db`** — the SQLite database. Local only, not in this repo, rebuilt by `src/build_sqlite.py`. Four tables: 1,524 raw rows, 1,500 fixed rows, 41 products, 300 register rows.

**`sql/dq_checks.sql`** — the 10 checks the client keeps. It is both an output of the delivery and an input to the client's next file.

The sample inputs stay in the repo as the proof trail: the raw CSV, the defect manifest, and the data dictionary. Every number above traces back to them.

## 9. Data-quality checks

`src/checks.py` holds 70 checks. I ran it on the sample and all 70 pass. The checks recompute from the CSV files, the database, and the workbook. They do not trust a number typed in the README or the report. If the data changes, the checks fail loudly.

The checks fall into six groups.

**File shape (5 checks):** 1,524 rows received; 1,500 unique order IDs; the fixed file has 1,500 rows; its order IDs are unique; it keeps every original order ID, so no order was lost in fixing.

**Audit against the manifest (17 checks):** exactly 300 defects; one check per defect type, each count matching the planted manifest; 300 distinct orders affected; defect IDs DQ-0001 to DQ-0300, unique and complete; severities 85 Critical, 105 High, 110 Medium; the summary JSON agrees with the register.

**Money reconciliation (5 checks):** raw total PKR 17,588,070; fixed total PKR 17,350,640; overstatement PKR 237,430; duplicates account for PKR 212,830; wrong totals account for PKR 24,600.

**Fixed-file integrity (10 checks):** every fixed row totals quantity times price; no negative quantities; no duplicate order IDs; only canonical payment values remain; no blank cities; all dates in ISO form; 276 flagged rows and 1,224 OK; the 1,224 split into 1,200 clean plus 24 kept duplicate copies; the 9 zero-price rows are still there, never invented; the 22 orphan codes are still there, flagged.

**SQLite and SQL (16 checks):** the four table counts, 1,524, 1,500, 41, and 300; the database fixed total matches the CSV; exactly 10 SQL checks in the file; and one check per query, each returning exactly its planted count on the raw table.

**Workbook structure (8 checks):** the three sheet names in order; the OK-count KPI is labelled "Rows with no flag", not "Clean orders"; the rows-received and fixed-total KPIs are live formulas; one native bar chart; the register sheet has 301 rows with its header; the fixed sheet has 1,501 rows with its header; fixed totals are numbers, not text.

**Report numbers (9 checks):** the report text states the raw total, fixed total, overstatement, duplicate amount, wrong-total amount, 300 defects, 20.0%, and the two percentages, 1.3% overall and 1.2% on duplicates alone.

That is 5 + 17 + 5 + 10 + 16 + 8 + 9, which is 70.

Beyond the script, I verified a few things by hand for this document. The register matches the manifest order ID for order ID on all 12 types, not just on counts. The 24 duplicate copies are exact copies of their originals. A clean rebuild in a separate folder — generate, audit, fix, load, report, workbook, check — passed all 70 checks and reproduced the raw CSV, manifest, register, summary, fixed CSV, and report byte for byte. The rebuilt workbook differs in bytes, as spreadsheet files carry build metadata, but its sheets, rows, and formulas are the same.

What the checks do not cover, I should state. They pin the SAMPLE's expected values, so on a real client's file they fail by design until the expected numbers are updated. They need the database to exist: on a fresh clone, `src/build_sqlite.py` must run before `src/checks.py`, or the checks stop with a missing-table error, because the database is not committed. They check that summary formulas exist; they do not calculate them. And they do not check the fixed file's header, which is how the duplicated `audit_flag` column in section 4 passes unnoticed.

## 10. How to run / reproduce

From a fresh clone of this repo, five steps reproduce the sample:

1. Clone the repo and move into its folder: `git clone https://github.com/mhkh-stock/p13-data-quality-audit-pack` then `cd p13-data-quality-audit-pack`. Install the one dependency: `pip install -r requirements.txt` (openpyxl 3.1.2, verified with Python 3.12). The audit itself is standard library only.
2. Run the audit and the fix: `python3 src/audit.py` then `python3 src/fix_data.py`. The raw sample file is already in the repo. Expect 300 defects on 300 orders, then a fixed file of 1,500 rows with 276 flagged.
3. Build the database, the report, and the workbook: `python3 src/build_sqlite.py`, `python3 src/analyze.py`, `python3 src/build_workbook.py`. The database step is required before the checks, because the database file is not in the repo.
4. Run the checks: `python3 src/checks.py`. Expect "70 passed, 0 failed".
5. Open `outputs/data_quality_audit_SAMPLE.xlsx` in Excel, LibreOffice, or Google Sheets. The Audit Summary shows 1,524 rows received, 300 orders with a defect, a fixed total of PKR 17,350,640, and 276 rows still flagged.

One optional path, outside those five steps: to regenerate the SAMPLE data itself, run `python3 src/generate_data.py` before step 2. Seed 20261109 makes the raw CSV and manifest identical to the ones in the repo.

For a real client, put their file at `data/raw/orders_SAMPLE.csv` in the same 12 columns, put their product master in `src/audit.py` and the category map in `src/fix_data.py`, set the file's last date in `src/audit.py`, and re-run steps 2 to 4. Do not run the generator. Update the sample text in the report and workbook scripts, and update the expected values in `src/checks.py`. Until those expected values are updated, the checks fail on client data by design. That failure is the reminder, not a sign the audit is wrong.

## 11. Results

These results describe the SAMPLE data. They show what the audit surfaces. The defects were planted, so the pattern is illustrative. The method, the register, and the reconciliation are the real result.

**One order in five is dirty.** 300 of 1,500 orders carry a defect, and 85 of the 300 defects are Critical. A file like this is usable after the fixes in this pack. It is not usable as received. No report, tax figure, or stock decision should be taken from the raw file.

**Duplicates are the expensive defect.** The 24 duplicate orders inflate the headline by PKR 212,830. The 18 wrong totals add PKR 24,600. Together the raw file overstates sales by PKR 237,430, or 1.3%. The duplicates are exact copies, which points to double-entry at the till rather than two real sales. The fix drops the later copy of each pair and recomputes every wrong total. After the fix, every row multiplies out.

**The email column is the weakest link.** 90 of 1,524 rows, 63 blank and 27 malformed, cannot be used for customer contact. That is 5.9% of the file, and email quality at 94.1% is the only column below 97%. This is not a data fix. It is a process fix: make email required at the till and validate the format before the order saves. The register names the 90 orders so the shop can chase them.

**Grouping columns are quietly broken.** 41 blank cities, 31 wrong categories, and 38 payment values in seven spellings do not change the grand total. They break every report that groups by city, category, or payment. These are all fixable from the data and the master, and the fixed file fixes them.

**131 defects stay flagged, on purpose.** Missing and invalid emails, zero prices, future dates, and orphan codes need the shop's own knowledge. The fixed file keeps their original values and flags them. That honesty is what separates an audit from a silent clean-up.

**The audit proved itself.** It found all 300 planted defects without reading the manifest, type by type and order by order. The 10 SQL checks return exactly their planted counts on the raw file. All 70 checks pass, and a clean rebuild reproduces the outputs.

If this were a real client's audit, my reading would be: use the fixed file, work the 131 flagged rows with the register in hand, fix the till process for email and duplicates, and run the SQL checks on every new file before reporting from it. The next question would be whether the same defects return next month, which one file cannot answer. The checks are how that gets answered.

## 12. Limitations & honest notes

I keep this section blunt. A client should know the edges before paying, not after.

- **SAMPLE data only.** Al-Noor Traders is fictional. The 300 defects were planted on disjoint rows, one per affected order, so every count could be verified exactly. A real file has overlapping defects, defect types this sample does not show, and no manifest to check against. The findings show the method working. They are not evidence about any real shop.
- **The fixed CSV has a duplicated `audit_flag` column.** As committed, and as the fix script rebuilds it, the header names `audit_flag` twice and each row carries the same flag value twice. The cause is in `src/fix_data.py`: the field list is built from the first row's keys after the flag was added to that row, then the flag name is appended again. Everything downstream reads by column name, so no number is affected, and the workbook and database hold one flag column. A client importing the CSV into a strict tool may still trip on the repeated header. The checks do not test the header, so they do not catch it.
- **The SQL checks do not cover payment spellings.** Ten queries cover 12 defect types. Future and malformed dates share one query. Non-standard payments have no query, so a client running only the SQL would miss that defect type on the next file. The Python audit catches it.
- **The SQL checks run on the raw table as received.** Duplicate copies are included, so on a real file a defect carried by a duplicated order would be counted on both copies. The Python audit skips duplicate copies and counts each defect once. In this sample the duplicated orders carry no other defect, so the SQL counts are exact. On a real file they can overstate.
- **Some columns are not audited.** `customer_name` and `product_name` have no defect type. A blank customer name or a product name that disagrees with the master passes unnoticed. City values are checked for blankness only, not against the six known cities. A unit price that disagrees with the master's price is not flagged, and a negative price is not flagged either: the zero-price rule tests for exactly 0, and the total check only runs when price is zero or above.
- **The fix step assumes the sample's variants.** Payment standardisation maps the seven spellings in this file. A new spelling, or one with stray spaces, stops the fix step with a key error instead of being flagged. The malformed-date fix assumes DD/MM/YYYY. A date that does not parse at all is flagged by the audit under the same type, and the fix step would fail on it. A non-numeric quantity is flagged as a negative quantity by the audit and would also stop the fix step. These cases do not occur in the sample. A real file needs them handled.
- **Sample constants in the scripts.** The shop name, audit date, file window, and last date are written into the audit, report, and workbook scripts. Some report sentences carry sample counts as text. The product master is duplicated across three scripts. All of these must be set to the client's facts on a real order.
- **Checks pin the sample and need the database.** The expected values in `src/checks.py` are this sample's numbers. They must be updated before the checks mean anything on client data. And because the database is not committed, `src/build_sqlite.py` must run before `src/checks.py` on a fresh clone.
- **The workbook needs a calculating reader.** openpyxl writes formulas without cached values. Opened in Excel, LibreOffice, or Google Sheets, the summary calculates. Read by a tool that does not calculate, the KPI cells show blank.
- **One file, one window.** This audit says what is wrong with this file. It does not watch the next file. The SQL checks are the bridge to that, and a monthly re-audit is a bigger engagement.

None of these limits break the core promise. The client gets every defect named by row and severity, a fixed file that invents nothing, the money reconciled to the rupee, and checks to keep. The limits mark where this project ends and a bigger engagement would begin.

## 13. File structure

Every file below is in this repo on GitHub, except `data/processed/orders.db`, which is local only and rebuilt by the scripts. I checked the repo contents directly before writing this list. The workbook and `.gitignore` are committed. The database is not, by design.

```text
p13-data-quality-audit-pack/
├── README.md                    Project summary, findings, and
│                                verified numbers
├── DOCUMENTATION.md             This document
├── PACKAGE-NOTE.md              Service tiers and what is not included
├── LICENSE                      Licence file
├── requirements.txt             openpyxl 3.1.2, pinned
├── .gitignore                   Python, OS, and database-file rules
├── data/
│   ├── README.md                Data dictionary and known quirks
│   ├── raw/
│   │   ├── orders_SAMPLE.csv    1,524 SAMPLE rows as received
│   │   └── defect_manifest.json The 300 planted defects, by type
│   │                             and order ID (proof only)
│   └── processed/
│       ├── orders_FIXED.csv     1,500 fixed rows with audit_flag
│       └── orders.db            SQLite database, LOCAL ONLY,
│                                rebuilt by build_sqlite.py
├── outputs/
│   ├── data_quality_audit_SAMPLE.xlsx
│   │                            The deliverable: summary, register,
│   │                            and fixed data, live formulas
│   ├── audit_report.md          Findings report
│   ├── audit_summary.json       Counts by type, severity, column
│   └── defect_register.csv      300 defects, one row each
├── sql/
│   ├── schema.sql               Four-table star-lite schema
│   └── dq_checks.sql            The 10 SQL checks the client keeps
└── src/
    ├── generate_data.py         Builds the SAMPLE file, seed 20261109
    ├── audit.py                 Detects the 12 defect types,
    │                            writes register and summary
    ├── fix_data.py              Applies the fixes, flags the rest,
    │                            writes the fixed file
    ├── build_sqlite.py          Loads raw, fixed, master, and
    │                            register into SQLite
    ├── analyze.py               Regenerates the findings report
    ├── build_workbook.py        Builds the Excel workbook
    └── checks.py                70 checks over data, database,
                                 SQL, workbook, and report
```

How the files connect, in one line each:

- `generate_data.py` writes the raw sample and the manifest. Nothing else writes raw data, and it never runs on a client file.
- `audit.py` reads the raw file and writes the register and summary. It never reads the manifest.
- `fix_data.py` reads the raw file and the register, and writes the fixed file.
- `build_sqlite.py` reads the schema, both CSV files, and the register, and writes the local database.
- `analyze.py` reads the summary and both CSV files, and writes the report.
- `build_workbook.py` reads the register and the fixed file, and writes the workbook.
- `checks.py` reads everything, including the manifest, and writes nothing.
- `README.md` is the short version of this document. I left it untouched when adding this file.

That is the whole project. One file in, every defect named, what can be fixed fixed, what cannot flagged, and the checks left behind so the same errors cannot come back unnoticed.
