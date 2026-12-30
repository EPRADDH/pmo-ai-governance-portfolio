# Power BI PMO Governance Dashboard — Technical Documentation

## 1. Objective
Provide executives (CTO, PMO Head, Delivery Head) with a single source of truth tracking **Portfolio Health, Budget Burn, Stage-Gate Compliance, RAID Exposure, and AI Adoption** across enterprise programs.

---

## 2. Data Model (Star Schema)

### Fact Table
* **`Fact_Portfolio`** (`portfolio_sample_data.csv`): Core project metrics, budget vs. actuals, RAG status, risk scores, and AI maturity levels.

### Dimension Tables (Recommended for Production)
* **`Dim_Date`**: Standard calendar table (`Date`, `Year`, `Quarter`, `Month`, `Week_Number`)
* **`Dim_BusinessUnit`**: `Business_Unit`, `VP_Owner`, `Strategic_Pillar`
* **`Dim_StageGate`**: `Stage_Gate`, `Gate_Order`, `Mandatory_Exit_Artifact`

---

## 3. Core DAX Measures

```dax
-- Total Approved Budget ($K)
Total Budget = SUM(Fact_Portfolio[Budget_USD_K])

-- Total Actual Spend ($K)
Total Actual = SUM(Fact_Portfolio[Actual_Spend_USD_K])

-- Budget Variance ($)
Budget Variance = [Total Budget] - SUM(Fact_Portfolio[Forecast_USD_K])

-- Budget Variance (%)
Budget Variance % = DIVIDE([Budget Variance], [Total Budget], 0)

-- Portfolio On-Time Delivery %
Avg On-Time % = AVERAGE(Fact_Portfolio[On_Time_Pct])

-- Count of Red Status Projects
Red Projects = CALCULATE(COUNTROWS(Fact_Portfolio), Fact_Portfolio[RAG_Status] = "Red")

-- AI Transformation Portfolio Share %
AI Portfolio % = 
DIVIDE(
    CALCULATE(COUNTROWS(Fact_Portfolio), Fact_Portfolio[Category] = "AI Transformation"),
    COUNTROWS(Fact_Portfolio),
    0
)