

PROJECT NAME: STOCK MANAGEMENT SYSTEM

TASK: STOCK MOVEMENT IMPLEMENTATION

1. INTRODUCTION

The Stock Management System is a Java application
used to manage warehouse stock movements.

It processes stock IN and stock OUT operations
and calculates the available stock balance.

2. TOOLS USED

- Java
- Eclipse IDE
- CSV files
- Java Collections Framework

3. FEATURES

- Item management
- Stock movement management
- Stock IN operation
- Stock OUT operation
- Warehouse-wise stock balance
- Sufficient stock validation
- Insufficient stock rejection
- CSV input processing

4. IMPLEMENTATION

Item.java:
Stores item information and SKU.

StockMovement.java:
Stores stock movement information.

CsvStockLoader.java:
Reads stock movement records from CSV.

StockBalance.java:
Calculates available stock balance.

Main.java:
Runs the stock management application.

StockBalanceTest.java:
Checks all stock movement records.

ValidationTest.java:
Performs validation test cases.

5. STOCK CALCULATION

Stock IN:
New Balance = Current Balance + Quantity

Stock OUT:
New Balance = Current Balance - Quantity

Stock OUT is rejected when available stock
is less than the requested quantity.

6. VALIDATION TESTING

T01 - Normal Input
T02 - Empty Input
T03 - Insufficient Stock
T04 - Sufficient Stock
T05 - Stock IN

7. ASSUMPTIONS

- Sample data is synthetic.
- SKU identifies an item.
- Movement quantity must be positive.
- Stock cannot become negative.
- Stock is tracked separately by warehouse.

8. LIMITATIONS

- Data is loaded from CSV files.
- Stock balances are stored in memory.
- Database persistence is not implemented.
- CSV format supports simple comma-separated values.

9. CONCLUSION

The application demonstrates stock movement
processing, warehouse-wise balance calculation,
and sufficient/insufficient stock validation.
