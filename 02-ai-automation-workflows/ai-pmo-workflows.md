```markdown
# AI-Enabled PMO Automation Workflows

These workflows demonstrate how to eliminate manual status chasing and introduce early-warning risk detection across the project lifecycle using modern automation tools (e.g., **n8n**, **Power Automate**, **Python**, and **LLM APIs**).

---

## Workflow 1: Automated Weekly Executive Status Brief
* **Problem:** PMs spend 6–10 hours/week manually compiling PPT slides and status emails.
* **Trigger:** Scheduled every Friday at 14:00.
* **Pipeline:**
  1. **Data Ingest:** Pull updated project rows from Jira / Azure DevOps / SharePoint CSV.
  2. **Delta Detection:** Compare current week vs. previous week for milestone slippage, budget variance > 5%, or new High-severity risks.
  3. **LLM Synthesis:** Pass structured JSON diff to an LLM with a strict prompt outputting: *Overall Health, Top 3 Wins, Top 3 Blockers, Decisions Needed*.
  4. **Human-in-the-Loop (HITL):** Send draft to the PMO Lead via Slack/Teams for 2-minute approval.
  5. **Distribution:** Publish approved brief to email/Confluence.
* **Impact:** ~65% reduction in manual reporting effort.

---

## Workflow 2: Meeting Transcript → Action Items & RAID Log Extractor
* **Problem:** Decisions and risks made in steering committee calls are lost or logged late.
* **Trigger:** New call recording/transcript saved in SharePoint or Google Drive.
* **Pipeline:**
  1. **Extract:** Parse transcript with speaker labels.
  2. **Structured Output (JSON):** Extract `Action_Item`, `Owner`, `Due_Date`, `Risk_Flag`, and `Decision_Made`.
  3. **Validation Gate:** Flag any action item missing an owner or due date.
  4. **Auto-Update:** Append validated items to the central RAID Log and create Jira/Planner tasks.
* **Impact:** 100% traceability from executive meetings to tracked tasks within 10 minutes.

---

## Workflow 3: Predictive "Watermelon Project" Early-Warning Alert
* **Problem:** Projects report "Green" manually while underlying ticket aging, PR delays, and blocker counts indicate trouble.
* **Trigger:** Daily check against delivery trackers.
* **Logic:**
  * Compare **Reported RAG** (`Green`) against **Objective Signals**:
    * Blocked tasks > 3 days
    * Sprint carryover rate > 25%
    * Budget burn rate > Milestone completion % by ≥ 10%
  * If ≥ 2 objective signals trigger while status is `Green`, flag as **`⚠️ Governance Alert: Status Verification Required`** and notify the Program Director.