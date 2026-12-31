# Loan-Collections-and-Portfolio-Health
A Power BI project that tracks disbursement, collection performance and credit risk across 12 branches of a microfinance outfit.

## Business questions
1. How large is the portfolio, and how fast is it growing?
2. Is collection efficiency meeting the 95% target?
3. How much of the book is at risk, and where?
4. Which accounts should be chased first?

## Headline metrics
<img width="445" height="455" alt="image" src="https://github.com/user-attachments/assets/9587a24d-4c45-4b3b-915b-29224332842f" />
Metric	Value
Total disbursed	₦1.60bn (7,651 loans)
Outstanding portfolio (excl. written off)	₦485.87M
Active loans	2,792
Average loan size	₦208,784
Collection efficiency	92% (target 95%)
PAR30	9.3%
NPL ratio (PAR90)	4.5%
Overdue amount	₦110.50M
Write-off rate	2.4%
First-payment default	10.3%

## Dashboard

<img width="4012" height="2300" alt="Loan collection real1_page-0001 (1)" src="https://github.com/user-attachments/assets/d755737c-64fd-469e-84a6-5f4fc9c2d85a" />

The dashboard also has Borrowers, Repayment Trends and Branch Performance pages. Year, Branch and Product filters are available.

Key findings
Collections are below target. Efficiency is 92% against 95%, and only three months from February 2025 to October 2026 beat the target (February 2025, July 2025 and May 2026).
Lending has grown sharply. Monthly disbursement rose from under ₦10M in January 2025 to a peak of about ₦180M in September 2026. New loans can make risk ratios look lower, so newer cohorts need monitoring.
Most of the book is current. About ₦387M (80%) is current, while ₦45M is more than 30 days late, including ₦22M over 90 days.
Abeokuta carries the highest risk. Its PAR30 is 17.8%, almost twice the portfolio's 9.3%. Lekki (12.6%) and Port Harcourt (12.1%) follow.
Risk grade separates borrowers well. PAR30 rises steadily from grade A to E, reaching roughly 20% for D and over 25% for E.
Early default is high. 10.3% of loans missed the first instalment.
Mobile App is the main channel. It accounts for ₦885M (about 55%) of disbursement, followed by Agent (₦513M) and Branch (₦199M).
Recommendations
Prioritise recovery in Abeokuta, Lekki and Port Harcourt.
Tighten approval terms or limits for grade D and E borrowers.
Review affordability and verification checks to reduce first-payment default.
Follow up accounts early, before they pass 30 days late.
Track collection efficiency monthly by branch and agent against the 95% target.
Tools

Excel and Power Query (cleaning), Power BI (modelling and visualisation).

Repository structure
├── README.md
├── dashboard/   .pbix file
├── data/        sample or anonymised data
├── images/      dashboard screenshots
└── docs/        methodology and data dictionary
Data

Source: [public, synthetic or anonymised company data]

Author

Olanma Ikwuagwu · GitHub
