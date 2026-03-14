# Project 2: Home Care Service Delivery and Client Satisfaction Analytics

**Employer:** CBI Health | **Role:** Data Analyst, Home Care Services Analytics
**Methods:** XmR Control Chart (Home Care Visit Completion Rate) + p-Chart (Client Satisfaction Rate)
**Tools:** Python (numpy, matplotlib), SPC, HCCSS Service Standards, Ontario Home Care Quality Standards

---

## Business Context

CBI Health delivers home care services across Ontario and Western Canada under HCCSS (Home and Community Care Support Services) contracts and private-pay arrangements, providing personal support worker (PSW) care, nursing, therapy, and companion services. Home care visit completion rate and client satisfaction rate are primary service delivery KPIs aligned to HCCSS service standards and Ontario Home Care Quality Standards. This project applied SPC to 24 months of home care delivery data spanning personal care (38.4%), nursing (28.4%), therapy (18.4%), and companion services (14.8%) to identify service variation drivers and support workforce and scheduling investment decisions.

---

## XmR Analysis: Home Care Visit Completion Rate (X-bar = 88.4%)

The Individual (X) chart tracked the monthly proportion of scheduled home care visits completed as planned (on-time, full duration, correct care provider). Control limits: X-bar ± 3σ (σ = MR-bar / 1.128).

**Out-of-Control Events:**

1. **Month 4 — COVID-19 PSW Shortage and PPE Constraint (below LCL, 78.4%):** Provincial COVID protocols requiring full PPE for all home care visits — combined with provincial PSW workforce absenteeism from COVID exposure and isolation requirements — reduced available care hours by 28%. Visit completion rate fell 10.0pp below X-bar. HCCSS activated contingency protocols; CBI redeployed nursing staff to highest-priority PSW care visits.

2. **Month 13 — CBI Connect Scheduling Platform Launch (above UCL, 96.4%):** Launch of CBI's proprietary scheduling optimisation platform — integrating client geography, PSW skill matching, travel time modelling, and real-time availability management — drove visit completion 8.0pp above UCL. Late/missed visits declined 64% in the first quarter post-launch; platform reduced mean scheduling time per visit from 8.4 minutes to 1.6 minutes.

3. **Month 21 — Winter Weather and PSW Agency Turnover (below LCL, 78.8%):** Combined impact of severe winter weather disrupting PSW travel across Ontario (January ice storm) and elevated PSW turnover at contracted agency partners — driven by competing healthcare worker demand post-pandemic — reduced visit completion 9.6pp below X-bar. CBI activated direct PSW hiring pipeline to reduce agency dependency.

---

## p-Chart Analysis: Client Satisfaction Rate (p-bar = 88.4%, n = 500/month)

The p-chart tracked the proportion of home care clients rating their service excellent or very good on standardised satisfaction surveys aligned to HCCSS reporting. UCL/LCL: p-bar ± 3√(p-bar(1−p-bar)/n).

**Out-of-Control Events:**

1. **Month 6 — COVID PPE Client Anxiety (below LCL, 82.4%):** Full PPE requirements — masks, gowns, face shields — created discomfort and reduced perceived warmth of interactions for home care clients, particularly elderly clients with cognitive decline who found masked PSW faces disorienting. Satisfaction fell 6.0pp below LCL. Corrective action: CBI implemented PPE introduction protocols — verbal identification, clear face shields, familiar voice cues — with demonstrated 3.8pp satisfaction recovery within 6 weeks.

2. **Month 14 — Care Quality Dashboard and Proactive Outreach (above UCL, 94.8%):** Launch of CBI's Care Quality Dashboard — providing real-time satisfaction tracking, automated outreach to dissatisfied clients within 48 hours, and supervisor review of below-benchmark visits — drove satisfaction 6.4pp above UCL. Dashboard reduced mean time-to-resolution for client concerns from 12 days to 2 days. Signal sustained for 5 consecutive months.

3. **Month 22 — Agency PSW Consistency Gap (below LCL, 82.2%):** Elevated agency PSW turnover (corresponding to the Month 21 workforce event) reduced care consistency — clients receiving services from multiple unfamiliar PSWs within short periods reported lower relationship quality and care continuity. Satisfaction fell 6.2pp below LCL. Response: CBI expanded direct-hire PSW workforce to 72% of total care hours (up from 58%), improving consistency scores.

---

## Key Findings & Impact

- CBI Connect scheduling platform drove the largest visit completion improvement (+8.0pp), reducing late/missed visits by 64% and generating estimated annual cost avoidance of $1.2M in penalty fees and compensatory visits under HCCSS service contracts.
- Care Quality Dashboard reduced client concern resolution time from 12 to 2 days — at 500 monthly surveys, the proactive outreach model generated an estimated 32 additional satisfied client-months per month through early intervention.
- COVID PSW shortage below-LCL detection enabled HCCSS notification 3 weeks ahead of scheduled quarterly performance reporting, triggering contingency staffing support and preventing contract compliance breach.
- Direct PSW hiring expansion from 58% to 72% of care hours — driven by Month 21/22 agency turnover signals — improved both visit completion and satisfaction simultaneously, confirming workforce stability as the primary structural quality driver.
