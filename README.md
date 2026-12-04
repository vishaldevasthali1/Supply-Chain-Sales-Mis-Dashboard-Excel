Supply Chain & Sales MIS Dashboard | Microsoft Excel

Project Overview-
This interactive "Microsoft Excel MIS Dashboard" tracks end-to-end July 2026 billing, dispatch execution, payment receivables, and warehouse inventory health across 9 major automotive OEM clients and 2 warehouse locations ("Chakan_WH1" and "Pune_WH2"). Built using Power Query, Power Pivot, and dynamic PivotTables, this project highlights real-world supply chain risks—including billing discrepancies, overdue receivables, undispatched invoices, and working capital concentration.

Dashboard Preview-
<img width="1121" height="464" alt="Screenshot 2026-12-03 142224" src="https://github.com/user-attachments/assets/59f003ea-abb4-4122-be53-b9e16eb40cee" />

Headline KPIs (July 2026)
* Total Revenue (Incl. 18% GST):- ₹4,07,45,813 (₹4.07 Crore) | *Taxable Sales: ₹3,45,30,350*
* Total Dispatched Quantity:- 22,694 Units across 125 Challans
* Pending & Overdue Receivables:- 47 Invoices (₹1,34,41,450 Taxable Value)
* Average Delivery Time:- 1.74 Days
* Low-Stock SKUs:- 3 out of 8 SKUs below Reorder Level


Excel & Data Analysis Skills Demonstrated
* Power Query (ETL):- Connected and cleaned multi-sheet transactional data ("Invoices", "Dispatch_Logs", and "Inventory_Master"),        standardizing inconsistent vendor text entries and handling null delivery dates.
* Data Modeling (Power Pivot):- Linked billing, challan, and SKU master tables to enable cross-table reporting.
* Advanced Excel Formulas:- Used "XLOOKUP" / "VLOOKUP", "SUMIFS", 'IF', and variance checks ("Billed_Qty" vs. "Dispatched_Qty") to audit billing accuracy and flag low-stock items.
* Interactive Visualization:- Built dynamic **PivotTables**, **KPI Cards**, **Slicers**, and **Conditional Formatting** rules for executive decision-making.

Key Business Insights & Audit Findings

1. Billing vs. Dispatch Discrepancy
* On Challan "CHN-2026-006" (Hero MotoCorp), 60 units of SKU-106 (Brake Caliper Assembly) were billed while only 50 units were physically dispatched (a 10-unit variance), requiring immediate verification for a backorder shipment or credit note.

2. Receivables & Cash Flow Risk
* Out of ₹3.45 Crore in taxable sales, ₹30,12,800 is Overdue and ₹1,04,28,650 is Pending across 47 invoices.
* Top revenue contributors—Hero MotoCorp (₹1.06 Cr), Mahindra Auto (₹80.50 L), and Force Motors (₹58.82 L)—represent the largest share of open receivables requiring collection follow-up.

3. Undispatched Invoices & In-Transit Shipments
* Out of 125 total orders, 103 are Delivered, 10 remain In-Transit, and 12 invoices (dated 22–31 July) are Pending Dispatch** with "NULL: E-Way bills—creating month-end GST and tax compliance exposure.

4. Warehouse Inventory & Working Capital Concentration
* 3 out of 8 SKUs ("SKU-102" Hydraulic Valve, "SKU-104" Aluminum Chassis Plate, and "SKU-108" Gearbox Shaft Pin) have fallen below their safe reorder levels.
* "Chakan_WH1" holds 78.5% (₹23,87,230) of the total ₹30,40,730 working capital, with "SKU-106" alone locking ₹14,02,200 (46.1%) of total inventory value.

 Actionable Recommendations
1. Sync Invoicing with Physical Dispatch:- Enforce a checkpoint to generate tax invoices and E-Way bills only when material is physically staged and ready for vehicle loading.
2. Rebalance Working Capital:- Review safety stock norms for "SKU-106" at "Chakan_WH1" and shift toward smaller, more frequent replenishment batches to free up locked cash.
3. Accelerate Overdue Collections:- Prioritize payment follow-ups on the 47 open invoices, starting with overdue OEM accounts.
4. Daily Transporter POD Tracking:- Follow up daily with logistics partners ("BlueDart", "VRL", "SafeExpress", "TCI Freight") on the 10 "In-Transit" shipments to confirm whether deliveries are delayed or missing Proof of Delivery (POD) updates.
5. Trigger Reorders for Low-Stock SKUs:- Raise immediate replenishment orders for "SKU-102", "SKU-104", and "SKU-108" to prevent assembly-line shortages.

---

How to Use This File
1. Download the ".xlsx" workbook from this repository.
2. Open it in Microsoft Excel (2016 / 365) and click Enable Content if prompted for Power Query / PivotTable connections.
3. Use the dashboard Slicers to filter performance by **Customer, Warehouse Location, Payment Status, or Delivery Status.

Author
Vishal Devasthali
Aspiring MIS Executive | Power BI Developer | 3 Years in Supply Chain & SAP Operations 
Email: vishal.devasthali1@gmail.com  
LinkedIn: [linkedin.com/in/vishal-devasthali-6b6b0b22b/]

