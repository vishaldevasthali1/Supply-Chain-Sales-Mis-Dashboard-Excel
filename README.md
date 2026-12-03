<img width="1116" height="459" alt="image" src="https://github.com/user-attachments/assets/abb70def-5b8f-4f10-a661-5be90b7daa9e" /># Supply-Chain-Sales-Mis-Dashboard-Excel
Generated an interactive dashboard on Excel.  Analyzed 3 different sheets named Invoice, SKU & Transport details having 125 rows.
Use VLOOKUP for connect cross sheet, SUM-IF for sum of dispatched qty, IF function for check Low stock SKU count and Created pivot tables for various calculations.
In dashboard there are 5 KPI cards Total Revenue,  Total Dispatch Qty, Pending/OD Receivables, Avg Delivery Days & Low Stock SKU Count.
There are 5 Slicers Customer Name, Category, Payment Status, Delivery Status & Warehouse Location with Timeline (Invoice Date).
There are 5 charts Daily Revenue, Customer wise Revenue, Working Capital By Warehouse, Payment Status & Delivery Status.
There are 5 Brainstorming questions & Recommendations also in a sheet which relate the business and help the decision maker to take decisions easily.

This project is all about how Sales, Stock and Transporter inter connected with each other and how it impact to the business.

SKU Table- there are total 8 SKU in SKU table in both the warehouse ( Pune & Chakan).
           calculate working capital (unit cost * Closing Stock). it helps to Decision makers which SKU holds more capital..
           Calculate Low Stock SKU ( Reorder Level < Closing Stock ). it show how many stock are lying under Reorder Level.

Transport Table- Calculate delivery days so managers can check which transporter delivered material on time.
                 Use vlookup and show actual billed qty on transport sheet so manager can check difference in actual billed & actual dispatched.

Invoice Table- Calculate Total Amount with addition of Taxable & GST.
               Calculate how many Pending/OD Invoices generated in given timeline.



