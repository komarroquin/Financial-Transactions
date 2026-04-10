*Read this in [Español](README-es.md).*

# Financial Transactions & Risk Analysis Dashboard 📊💳

This project features an interactive **Power BI** dashboard designed to analyze a massive volume of financial transactions, user demographics, and credit/debit card issuance. 

The goal is to provide management with a data-driven decision-making tool based on clean data, Year-over-Year (YoY) performance metrics, and anomaly detection.

## 🛠️ Technologies & Tools
* **Power BI Desktop:** Data modeling, relational schema design, and UI/UX visualization.
* **Advanced DAX:** Dynamic measures, conditional formatting, time intelligence, and custom data labels (e.g., auto-formatting Thousands/Millions based on context).
* **Data Cleansing:** Resolved referential integrity issues (Date vs. Datetime) to eliminate blank/orphan records.
* **AI Integration (Claude + MCP):** Leveraged Claude via the Model Context Protocol (MCP) to iterate over complex DAX measures, interact with the semantic model, and automate exploratory data workflows efficiently.

## 💡 Key Insights & Findings
1. **Users & Demographics:** High debt-to-income ratio (139.4%) is specifically critical in the 26-35 age group, highlighting a potential risk segment.
2. **Card Issuance:** Major issuance peaks were identified around 2010, followed by a massive, aggressive surge in the 2020+ period.
3. **Transaction Risks:** Online transactions consistently show the highest error rate (2.28%) compared to physical Swipe transactions (1.49%), signaling a need for better digital gateway optimizations.

## 📂 Repository Structure
* `Financial_Transactions_Analysis.pbix`: Main Power BI project file.
* `/Screenshots`: High-resolution captures of the dashboard tabs (Transactions, Cards, Users).

---
*Project created as part of my portfolio for a Business & Data Analyst role.*