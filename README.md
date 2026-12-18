Stock Management System (Task 02: Implement Stock Movements)
Internship: Swynex Technologies — Java Developer Internship (Curriculum V2 / Task 02)
Environment: JavaSE-21, Eclipse IDE
Overview
This project builds on Task 01 by implementing a stock movement service that applies inbound (`IN`) and outbound (`OUT`) stock movements while preventing negative stock balances. It loads synthetic practice records from CSV files, tracks balances per item/warehouse, rejects outbound movements that exceed available stock, and verifies normal, empty-input, and constraint-violation cases.
Project Structure
```text
StckManagementTask-02/
├── src/
│   ├── Item.java               # Immutable stock item (final class, final sku)
│   ├── StockMovement.java      # Immutable stock movement with Direction enum (IN/OUT)
│   ├── StockBalance.java       # Tracks stock balances and blocks negative balances
│   ├── StockBalanceTest.java   # Unit-style checks for balance updates
│   ├── CsvStockLoader.java     # CSV parser with empty-file and duplicate-ID checks
│   ├── Main.java               # Entry point loading and applying movement records
│   └── ValidationTest.java     # Automated checks for T01, T02, and T03
├── data/
│   ├── practice-data.csv       # Supplied 24-record synthetic practice input
│   ├── data-dictionary.csv     # Field definitions and units
│   ├── mock-input.json         # Supplemental JSON copy of the 24 synthetic records
│   └── empty-input.csv         # Empty/header-only file used for T02 validation
├── docs/
│   └── README.txt              # Additional project notes
└── validation/
    ├── validation-results.csv  # Expected vs. observed test results and evidence
    └── *.png                   # Eclipse console screenshots (test evidence)
```
Input Data & Fields
All input files contain synthetic practice data only (no real customer records, credentials, or API keys):
`movement_id` — Unique, immutable identifier for each stock movement (e.g., `MOVEMENT-0001`).
`sku` — Immutable stock-keeping unit identifier for the item (e.g., `SKU-001`).
`direction` — Movement direction (`IN` or `OUT`).
`quantity` — Strictly positive integer quantity (`> 0`).
`warehouse` — Non-empty warehouse identifier (e.g., `WH-A`, `WH-B`).
(Note: `data/mock-input.json` mirrors the 24 synthetic CSV records in JSON format as a supplemental reference; `CsvStockLoader` reads CSV files.)
How to Run in Eclipse
Open Eclipse and go to File > Import... > General > Existing Projects into Workspace.
Select the `StckManagementTask-02` folder and click Finish (confirm JavaSE-21 is configured under JRE System Library).
Right-click `src/Main.java` → Run As > Java Application to load `practice-data.csv`, apply inbound/outbound movements, and print balances (rejecting any outbound movement that would go negative).
Right-click `src/ValidationTest.java` → Run As > Java Application to execute validation cases `T01`, `T02`, and `T03`.
Validation Cases
Recorded in `validation/validation-results.csv`:
T01 (Normal input): Valid inbound movement succeeds (`Stock Status: SUFFICIENT`, `Stock Added Successfully`).
T02 (Missing or empty input): Empty input file is rejected cleanly.
T03 (Constraint violation): Outbound movement exceeding available balance is rejected (`Stock Status: INSUFFICIENT`, `Stock Removal Rejected`) to prevent negative balances.
Assumptions & Limitations
Assumptions: Input CSV files follow the 5-column schema (`movement_id,sku,direction,quantity,warehouse`) with valid integer quantities and unique `movement_id` values. Initial stock balances start at `0` when no prior balance is loaded.
Limitations: Uses local CSV files instead of a database, runs via console output without a GUI, and uses simple comma splitting rather than full quoted-CSV parsing.
