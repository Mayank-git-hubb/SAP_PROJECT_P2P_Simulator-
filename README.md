# SAP Procure-to-Pay (P2P) Simulator

Interactive browser simulator for SAP MM-FI Procure-to-Pay flow with validation rules, KPI dashboard, and ABAP-style reporting.

## Author Details
- Name: Mayank Malik
- Roll Number: 2329126
- Branch: Computer Science and Communication Engineering
- Institution: KIIT University, Bhubaneswar

## Project Overview
This capstone project simulates the full SAP Procure-to-Pay process without a live SAP backend.

The app covers operational and accounting checkpoints from requisition to payment, and includes:
- Step-wise P2P transaction progression
- Dynamic document creation and document flow log
- Three-way matching and tolerance-based invoice control
- Payment blocking behavior for variances
- ABAP-style PO aging report with ALV-like output
- KPI dashboard and pipeline chart
- CSV and PDF export actions

## What Is New In This Version
1. UI refresh:
Modernized visual theme, gradient header, improved cards, responsive layout, and clearer hierarchy.

2. Business logic enhancements:
- Partial/over-delivery tolerance in GR (5%)
- Invoice tolerance checks (2% quantity, 1% amount)
- Automatic payment block when invoice variance exceeds tolerance

3. KPI dashboard:
- Total documents
- Open POs
- Blocked invoices
- Cycle value (USD)
- Pipeline chart for PR/RFQ/PO/GR/IV/PAY completion

4. Export support:
- Document trail export to CSV
- ALV report export to CSV
- PDF export via print view

## Technology Stack
- HTML5
- CSS3
- JavaScript (ES6)
- No external dependencies

## How To Run
1. Clone or download this repository.
2. Open SAP_P2P_Simulator.html in any modern browser.
3. Complete steps 1 through 6 from the left navigation.
4. Open Step 7 (ABAP Report) and run report execution.
5. Use export buttons for CSV/PDF output.

## Simulated Process Map

| Step | T-Code | Action | Simulated Tables |
| :--- | :--- | :--- | :--- |
| 1 | ME51N | Purchase Requisition creation | EBAN |
| 2 | ME47 / ME49 | RFQ quotation evaluation and vendor selection | EKKO, EKPO |
| 3 | ME21N | Purchase Order creation | EKKO, EKPO |
| 4 | MIGO (101) | Goods Receipt posting with delivery tolerance checks | MKPF, MSEG, MARD |
| 5 | MIRO | Invoice posting with 3-way match and tolerance logic | BKPF, BSEG, BSIK |
| 6 | F110 | Vendor payment run (blocked if invoice blocked) | BKPF, BSEG, BSAK |
| 7 | ZPO_AGING | Open PO aging report (ALV-style table) | EKKO, EKPO |

## Report Behavior
- Shows open and blocked POs for aging analysis
- Calculates days open based on PO date
- Excludes closed POs after successful payment
- Allows CSV export of ALV data

## Notes
- This is an educational simulator, not connected to real SAP ECC/S4HANA systems.
- Document numbers are simulated via random generation.
