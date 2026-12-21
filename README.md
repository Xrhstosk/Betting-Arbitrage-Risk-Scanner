🎯 Automated Odds & Asymmetric Risk Scanner (Sports Betting Scanner)

An automated system for collecting and analyzing sports betting odds in Python and PostgreSQL, which scans international markets in real time, detects low-margin opportunities (Low Margin / Asymmetric Risk), calculates the optimal stake distribution, and stores the data in a relational database.

🚀 What the Project Does
Fetches live data: Communicates via REST API (The Odds API) and collects the highest available odds per outcome (1, X, 2) across all active sports (Football, Tennis, Basketball, etc.), excluding unavailable bookmakers via a blacklist.
Calculates Risk and Stakes:
3-Way Markets: Allocates a predefined budget (€100 rounded to the nearest €5) so that the draw (X) remains near break-even (-€2.00 to +€2.00) and the sum of the other two outcomes yields a net positive result of $\ge +€2.00$.
2-Way Markets: Identifies matches without a draw where the combined net payout is $\ge +€2.00$.
Stores in the Database: Logs matches and recommended stakes into PostgreSQL, dynamically updating the odds (UPSERT) without creating duplicate records.
🛠️ Technologies & Libraries
Python 3 (requests, psycopg2, datetime, time)
PostgreSQL & pgAdmin 4 (Relational design, Constraints, UPSERT queries)
The Odds API (JSON REST API)
