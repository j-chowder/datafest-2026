# 🐾 Bridging Barriers: Environmental Analysis for Underserved Support
**UCLA DataFest 2026 — Team B12 Data Dawgs**
*Angeleena Poothavelil · Jonathan Pak · Serene Kang · Jaden Chou · Sadie Scott*

---

## What We Did
We built an **environmental barrier framework** for Stormont Vail Health — a rural Kansas health system — to identify which patients face the greatest socioenvironmental obstacles to receiving follow-up care after an ED visit.

## How We Did It

**1. Composite Barrier Index**
Integrated county-level data from the University of Wisconsin's County Health Rankings across all 19 counties in Stormont Vail's service area. We aggregated social, economic, and healthcare access indicators into a single patient-level score spanning Low → Moderate-Low → Moderate-High → High Barrier.

**2. Diagnosis Severity Mapping**
Mapped each patient's ICD-10 codes to the **Elixhauser Comorbidity Scale**, then averaged scores across barrier levels and race/ethnicity to identify severity patterns.

**3. ED Outcome Analysis**
Measured two post-discharge outcomes for screened ED patients: 14-day outpatient follow-up rate and 30-day repeat ED visit rate, segmented by documented social barrier type and primary diagnosis group.

## Key Insights

- **Counterintuitive comorbidity pattern:** Moderate-Low barrier patients showed the *highest* average Elixhauser scores — likely driven by documentation bias (high-barrier patients have less complete records) and differential access to care over time.
- **Follow-up gaps are large and predictable:** Patients with a documented social barrier had lower follow-up rates across every barrier type. The biggest gaps: housing instability (−21.9 pp) and transportation need (−17.0 pp).
- **Mental health diagnoses are the highest-risk cluster:** Emotional-state symptoms, major depression, bipolar disorder, and alcohol-related disorders combine high social barrier rates, high 30-day ED return rates, and low follow-up — making them the clearest targets for intervention.

## Recommendation
Use social-barrier screening as a **discharge navigation trigger**: schedule follow-up before the patient leaves, verify transportation and medication access, and assign proactive outreach for flagged patients — prioritizing housing and transportation barriers and the high-risk mental health diagnosis cluster.

---

**Data:** Stormont Vail Health EHR · UW County Health Rankings · ICD-10 / Elixhauser Comorbidity Scale
