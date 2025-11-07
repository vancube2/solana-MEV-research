# solana-MEV-research
Independent MEV research - validator sandwich MEV and stake correlation (work in progress).

Status: In progress - analysis & first draft documentation underway.

Objective
Analyze sandwich MEV extraction across Solana validators and investigate correlations with validator stake, uptime, and transaction patterns (30 - and 60-day windows).

 Structure
- data/ — contains reference CSVs used for correlation analysis.  
- charts/ — includes manually generated charts from Excel.  
- reports/ — contains written findings and documentation drafts.

Tools & Methods
- Data sources: Public validator data and MEV leaderboard exports (30-day & 60-day views).  
- Analysis: Excel, Google Sheets, and Notion for data cleaning, charting, and interpretation.
- Documentation: Markdown reports.

Quickstart
- Aggregated validator-level data from public dashboards  
- Tracked sandwich MEV rates for top 10 validators  
- Compared stake distribution vs. MEV extraction behavior  
- Derived insights around centralization and validator strategies

Goals
- Publish a public technical brief documenting methodology, reproducible steps, and findings.  
- Share learnings with Solana community and use as portfolio piece for protocol research roles.

  <img width="600" height="371" alt="Validator MEV Sandwich Rates (30d vs 60d)" src="https://github.com/user-attachments/assets/cabf075d-a883-433a-94b0-5b0aa3e65562" />
<img width="600" height="371" alt="Avg MEV Sandwich Rate by Stake Source (Top 10)" src="https://github.com/user-attachments/assets/58f93d54-dfcf-47f8-8a13-9449df0ef6b7" />
<img width="600" height="371" alt="Correlation Between Validator Total Stake and Sandwich MEV Rate (30d vs 60d)" src="https://github.com/user-attachments/assets/0609708c-99f4-4c66-a373-1ae3ab4bd939" />

