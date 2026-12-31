How the Workflow Runs
Schedule Trigger: Runs every Friday at 14:00.

Fetch Portfolio CSV (GitHub Raw / SharePoint / HTTP): Pulls your live portfolio_sample_data.csv.

Parse CSV & Flag Variances (Code Node): Automatically calculates Budget_Variance_Pct, flags any Red / Amber projects, and detects "Watermelon" signals (Green status with high risk score or low on-time %).

LLM Synthesis (OpenAI / Gemini / HTTP Request): Turns the structured portfolio summary into a crisp executive brief (Overall Health, Top 3 Wins, Top 3 Blockers, Decisions Needed).

Human-in-the-Loop (HITL) Approval (Slack / Teams / Email): Sends the draft to the PMO Lead with an explicit approval gate before executive distribution.