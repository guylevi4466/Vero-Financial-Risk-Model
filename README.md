🚦 Vero: Predictive Financial Traffic Light & Risk ModelA Data & Product Analytics Portfolio Project by Guy Daniel Levi, Welcome to my portfolio project!
This repository contains a comprehensive case study demonstrating how to translate complex psychological and business requirements into robust data architecture and functional SQL logic.

Role: Product Manager / Data AnalystTools 
Used: Product Analytics, Data Modeling (ERD), AI-Assisted SQL Generation (LLMs)
Methodology: This PRD and the accompanying database schema were mapped from scratch. I utilized AI (LLMs) as a technical thought partner to generate and validate the complex SQL pipeline required to test the logic, demonstrating the ability to leverage AI for rapid prototyping and technical execution

.1. Project OverviewVero is a financial app concept designed to reduce user anxiety through transparent, proactive insights. Traditional banking apps show a static balance, which often leads to late-month budget overflows.
The Goal: Develop an adaptive "Traffic Light" algorithm that tracks a user's spending pace vs. the time elapsed in the month, triggering preventive UX interventions before a budget is breached. Furthermore, to protect the company's liquidity, the system must enforce a Tiered Trust Model based on user tenure and salary stability

.2. Business Logic & Data ArchitectureThe Core Algorithm:Spending Pace Ratio = (% of Budget Consumed) / (% of Month Elapsed)🟢 Green (< 1.0): Healthy pace.🟡/🟠 Yellow/Orange (> 1.0): Spending too fast (severity depends on days remaining in the month).🔴 Red: Budget exceeded.

The Risk & Trust Model (Feature Gating):
Tier 1 (Newbie - < 2 Months): Observation only.
Tier 2 (Established - 2-5 Months): Eligible for minor interventions ("Spending Cool-down").
Tier 3 (Trusted - 6+ Months): Eligible for automated credit increases, provided is_salary_stable is TRUE. If a Tier 3 user loses salary stability, they enter a "Grace Period" where automated increases are frozen.(Placeholder: UI Mockup of the Traffic Light Dashboard will be added here)

3. AI-Generated SQL Data PipelineTo prove the logical architecture, the following query was engineered. It generates mock data, calculates dynamic time metrics, applies the core mathematical ratios, and translates them into actionable business statuses.WITH users AS (
    SELECT 101 AS user_id, DATE '2024-05-10' AS join_date, 5000 AS monthly_budget, TRUE AS is_salary_stable UNION ALL
    SELECT 102, DATE '2026-02-15', 3000, FALSE UNION ALL -- New User (Tier 1)
    SELECT 103, DATE '2023-11-20', 8000, FALSE UNION ALL -- Veteran User without stable salary (Grace Period)
    SELECT 104, DATE '2025-08-01', 4500, TRUE            -- Established User (Tier 2)
),

current_month_spend AS (
    SELECT 101 AS user_id, 2000 AS total_spent UNION ALL -- Normal pace
    SELECT 102, 2800 UNION ALL                           -- High pace 
    SELECT 103, 7500 UNION ALL                           -- High pace + No salary
    SELECT 104, 1500                                     -- Low pace
),

time_metrics AS (
    SELECT 
        EXTRACT(DAY FROM CURRENT_DATE) AS days_passed,
        EXTRACT(DAY FROM (DATE_TRUNC('MONTH', CURRENT_DATE) + INTERVAL '1 MONTH - 1 DAY')) AS total_days_in_month
),

user_metrics AS (
    SELECT 
        u.user_id,
        u.monthly_budget,
        COALESCE(s.total_spent, 0) AS current_spend,
        (COALESCE(s.total_spent, 0) / u.monthly_budget::float) AS budget_consumed_pct,
        (tm.days_passed / tm.total_days_in_month::float) AS time_elapsed_pct,
        (COALESCE(s.total_spent, 0) / u.monthly_budget::float) / NULLIF((tm.days_passed / tm.total_days_in_month::float), 0) AS spending_pace_ratio,
        EXTRACT(MONTH FROM AGE(CURRENT_DATE, u.join_date)) + (EXTRACT(YEAR FROM AGE(CURRENT_DATE, u.join_date)) * 12) AS tenure_months,
        u.is_salary_stable
    FROM users u
    LEFT JOIN current_month_spend s ON u.user_id = s.user_id
    CROSS JOIN time_metrics tm
)

SELECT 
    user_id,
    monthly_budget,
    current_spend,
    ROUND((budget_consumed_pct * 100)::numeric, 1) AS budget_used_pct,
    ROUND(spending_pace_ratio::numeric, 2) AS pace_ratio,
    
    CASE 
        WHEN budget_consumed_pct >= 1.0 THEN '🔴 Red'
        WHEN spending_pace_ratio > 1.0 AND EXTRACT(DAY FROM CURRENT_DATE) >= 21 THEN '🟠 Orange'
        WHEN spending_pace_ratio > 1.0 AND EXTRACT(DAY FROM CURRENT_DATE) < 21 THEN '🟡 Yellow'
        ELSE '🟢 Green'
    END AS traffic_light,
    
    CASE 
        WHEN tenure_months < 2 THEN 'Tier 1 (Newbie)'
        WHEN tenure_months BETWEEN 2 AND 5 THEN 'Tier 2 (Established)'
        ELSE 'Tier 3 (Trusted)'
    END AS user_tier,
    
    CASE 
        WHEN tenure_months >= 6 AND is_salary_stable = FALSE THEN '⚠️ Grace Period: Freeze Auto-Increase'
        WHEN tenure_months >= 6 AND is_salary_stable = TRUE THEN '✅ Eligible for Auto-Increase'
        WHEN tenure_months BETWEEN 2 AND 5 THEN '💡 Eligible for Cool-down'
        ELSE '🔒 No Credit Actions'
    END AS risk_action

FROM user_metrics
ORDER BY pace_ratio DESC;
4. Query Output (Simulated Results)Assuming the query is run on the 25th day of a 30-day month (83.3% of the month elapsed).| user_id | monthly_budget | current_spend | budget_used_pct | pace_ratio | traffic_light | user_tier | risk_action |


| 102 | 3000 | 2800 | 93.3% | 1.12 | 🟠 Orange | Tier 1 (Newbie) | 🔒 No Credit Actions |
| 103 | 8000 | 7500 | 93.7% | 1.12 | 🟠 Orange | Tier 3 (Trusted) | ⚠️ Grace Period: Freeze Auto-Increase |
| 101 | 5000 | 2000 | 40.0% | 0.48 | 🟢 Green | Tier 3 (Trusted) | ✅ Eligible for Auto-Increase |
| 104 | 4500 | 1500 | 33.3% | 0.40 | 🟢 Green | Tier 2 (Established) | 💡 Eligible for Cool-down |Key Takeaways from the Output:User 102 is spending too fast (Pace Ratio > 1), triggering an Orange warning. Because they are new (Tier 1), the system offers no credit solutions.User 103 is also spending too fast. They are a veteran (Tier 3), but their salary is unstable. The system gracefully applies a Grace Period, freezing automated credit risk rather than abruptly downgrading them.User 101 is perfectly on track (Pace < 1). As a stable Tier 3 user, they remain eligible for automated credit increases if needed.Feel free to explore the SQL code and adapt the logic for your own analytics workflows. UI Mockups and further dashboard visualizations will be added in future updates.
