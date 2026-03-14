# Project 1: Rehabilitation Outcomes and Functional Recovery Analytics

**Employer:** CBI Health | **Role:** Data Analyst, Rehabilitation Services Analytics
**Methods:** XmR Control Chart (Functional Outcome Improvement Rate) + p-Chart (30-Day Return-to-Function Rate)
**Tools:** Python (numpy, matplotlib), SPC, CIHI Rehabilitation Reporting, WSIB Functional Outcomes Benchmark

---

## Business Context

CBI Health is Canada's largest provider of community rehabilitation services, delivering physiotherapy, occupational therapy, speech-language pathology, and interdisciplinary rehabilitation across 275+ clinics nationwide. Functional outcome improvement rate and 30-day return-to-function (RTF) rate are primary rehabilitation quality KPIs aligned to CIHI rehabilitation reporting standards and WSIB functional outcomes benchmarks. This project applied SPC to 24 months of rehabilitation programme data spanning musculoskeletal (38.4%), neurological (28.4%), post-surgical (18.4%), and pain management (14.8%) programmes to identify variation drivers and support clinical quality improvement investment.

---

## XmR Analysis: Functional Outcome Improvement Rate (X-bar = 72.4%)

The Individual (X) chart tracked the monthly proportion of rehabilitation patients achieving clinically meaningful functional improvement (≥MCID on validated outcome measures). Control limits: X-bar ± 3σ (σ = MR-bar / 1.128).

**Out-of-Control Events:**

1. **Month 4 — COVID-19 Clinic Closure (below LCL, 62.8%):** Provincial COVID restrictions mandated closure of all non-emergency rehabilitation services for 8–10 weeks. Functional outcome improvement rate fell 9.6pp below X-bar as only emergency post-surgical and neurological rehabilitation continued via limited in-person capacity. The reduced volume cohort included higher-acuity patients with more complex recovery trajectories, depressing the overall improvement rate.

2. **Month 13 — CBI TeleRehab Platform Launch (above UCL, 82.4%):** Launch of CBI's integrated telerehabilitation platform — enabling real-time video physiotherapy, remote exercise monitoring, and digital outcome tracking — drove functional improvement 10.0pp above UCL. Patient adherence to home exercise programmes increased 42% with digital monitoring; outcome improvement rate sustained above X-bar for 7 consecutive months post-launch.

3. **Month 21 — Provincial PT/OT Shortage (below LCL, 63.2%):** A compounding PT/OT workforce shortage — driven by post-pandemic professional burnout, competing private sector opportunities, and immigration processing delays for internationally trained therapists — reduced average therapist caseload coverage by 18%. Functional outcome improvement fell 9.2pp below LCL as high patient-to-therapist ratios limited treatment frequency and quality.

---

## p-Chart Analysis: 30-Day Return-to-Function Rate (p-bar = 82.4%, n = 400/month)

The p-chart tracked the proportion of rehabilitation patients achieving return-to-function goals (work, ADL, or recreational activity) within 30 days of programme initiation. UCL/LCL: p-bar ± 3√(p-bar(1−p-bar)/n).

**Out-of-Control Events:**

1. **Month 6 — COVID Remote Care Gap (below LCL, 76.2%):** Patients requiring hands-on manual therapy — particularly post-surgical and neurological rehabilitation — experienced RTF delays when remote-only care was insufficient to achieve functional milestones. RTF rate fell 6.2pp below LCL as programme completion rates dropped for manual-therapy-dependent conditions. Corrective action: hybrid care protocols developed, combining telerehab for exercise and education with limited in-person sessions for manual therapy.

2. **Month 14 — Virtual Care Outcome Equivalence Confirmation (above UCL, 89.2%):** Internal outcomes analysis confirming statistical equivalence of telerehab vs. in-person outcomes for musculoskeletal and post-surgical conditions — published in CBI's clinical quality report — drove a 6.8pp above-UCL RTF surge as clinicians shifted appropriate caseloads to the more accessible telerehab pathway, reducing scheduling delays and no-shows. Signal sustained for 5 consecutive months.

3. **Month 22 — Waitlist Pressure from PT/OT Shortage (below LCL, 75.8%):** The Month 21 workforce shortage drove rehabilitation waitlists to an average 34 days (up from 12 days baseline), causing deterioration in patient functional status before treatment initiation. RTF rate fell 6.6pp below LCL as patients presenting later in their recovery trajectory required longer programmes to achieve RTF milestones. Corrective action: CBI activated priority intake protocols for time-sensitive surgical rehabilitation and neurological cases.

---

## Key Findings & Impact

- TeleRehab platform launch drove the largest functional improvement gain (+10.0pp), with 7 consecutive months of sustained above-X-bar performance — the only multi-month improvement signal in the 24-month series.
- Virtual care equivalence confirmation enabled caseload redistribution that reduced mean time-to-first-appointment from 18 days to 9 days for musculoskeletal cases — improving both RTF rate and patient experience scores simultaneously.
- PT/OT shortage below-LCL detection (Month 21) enabled 6-week earlier escalation to CBI's national workforce planning team compared to quarterly staffing review cadence — informing emergency international recruitment pipeline activation.
- COVID closure patient acuity analysis revealed that high-acuity patients (neurological, complex post-surgical) drove disproportionate improvement rate depression — informing risk-adjusted outcome reporting to WSIB and group plan sponsors.
