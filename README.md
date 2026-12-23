DecodeLabs Data Analytics: Project 1 (Data Cleaning & Preparation)

Intern: Ridwan Hassan


Program: DecodeLabs Internship


Tool used: Excel Power Query 

• Objective

Clean a raw e-commerce orders dataset by handling missing values, removing duplicates and correcting data formats, then document every change and prove the data is reliable.

• Dataset

- 1,200 orders, 14 columns
- Columns: Order ID, Date, Customer ID, Product, Quantity, Unit Price, Shipping Address, Payment Method, Order Status, Tracking Number, Items In Cart, Coupon Code, Referral Source, Total Price

• Cleaning Process

1. Kept the raw file untouched and worked on a copy.
2. Missing values: profiled every column. Only `Coupon Code` had blanks (309 rows). I replaced them with ‘NO COUPON’ because a blank means no coupon was used. I did not use the most common value, since that would invent discounts.
3. Duplicates: checked `Order ID` and full rows. No duplicates were found, so no rows were removed.
4. Formats: confirmed all dates are valid and set to ISO 8601 (YYYY-MM-DD), checked text for extra spaces, and confirmed prices use 2 decimals.
5. Consistency checks: confirmed `Total Price = Quantity x Unit Price` on every row.
6. Repeated Customer IDs were kept, since one customer can place several orders.




Screenshots of these checks are in the ‘screenshots’ folder.


• Repository Structure


├── README.md
├── data/
│   ├── raw/       (original dataset)
│   └── cleaned/   (cleaned dataset)
├── docs/
│   └── ChangeLog.pdf
└── screenshots/


• Key Learnings

- Cleaning is mostly about decisions: each fix needs a reason that can be explained.
- Documenting every change makes the work trustworthy and repeatable.
- Verification (counts and checks) is what proves the data is ready for analysis.


