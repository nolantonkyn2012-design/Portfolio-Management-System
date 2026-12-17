# Standard schema (draft, orchestrator owns this)
Company: id, name, sector, instrument (equity | senior_debt | mezz), currency
Period: company_id, period_end, period_type (Q|FY), fiscal_year_end_month
Metrics (per period, all in reporting currency units, state the scale): revenue, cogs, gross_profit, ebitda, adj_ebitda, net_income, cash, total_debt, interest_expense, capex, operating_cash_flow
Derived: gross_margin, ebitda_margin, net_leverage (net debt / LTM ebitda), interest_coverage (ebitda / interest), covenant_headroom
Covenants: company_id, name, type (max_leverage | min_coverage), threshold
Provenance on every value: source_file, location (sheet/cell or page/line), confidence (0-1), needs_review (bool)
