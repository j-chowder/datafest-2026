<img width="1288" height="726" alt="image" src="https://github.com/user-attachments/assets/f10f05db-2bef-4a47-87ff-e4abff404051" />

---

## What We Did
We built an **environmental barrier framework** for Stormont Vail Health — a rural Kansas health system — to identify, in the context of after an initial ED visit:
 - which patients face the greatest social barrers (environmental obstacles rooted in conditions where people live that prevent individuals from accessing or benefiting from medical care)
 - the effect of social barriers on rates of 14 day follow-ups
 - which specific diagnosis groups this problem is most concentrated in
 - and our recommended proposal to SVH on addressing this issue

## How We Did It

**1. Composite Barrier Index**

Integrated county-level data from the University of Wisconsin's County Health Rankings across all 19 counties in Stormont Vail's service area. We aggregated social, economic, and healthcare access indicators into a single patient-level score spanning Low → Moderate-Low → Moderate-High → High Barrier.

**2. Diagnosis Severity Mapping**

Mapped each patient's ICD-10 codes to the **Elixhauser Comorbidity Scale**, then averaged scores across barrier levels and race/ethnicity to identify severity patterns.

<img width="1287" height="725" alt="image" src="https://github.com/user-attachments/assets/7068c0b6-e790-4b25-b391-57e1a53b7cdc" />

---

**3. ED Outcome Analysis**

Measured two post-discharge outcomes for screened ED patients: 14-day outpatient follow-up rate and 30-day repeat ED visit rate, segmented by documented social barrier type and primary diagnosis group.

<img width="1287" height="722" alt="image" src="https://github.com/user-attachments/assets/710ddd58-0b05-471a-955c-aa71856646a1" />

## Key Insights

- **Counterintuitive comorbidity pattern:** Moderate-Low barrier patients showed the *highest* average Elixhauser scores — likely driven by documentation bias (high-barrier patients have less complete records) and differential access to care over time.
- **Follow-up gaps are large and predictable:** Patients with a documented social barrier had lower follow-up rates across every barrier type. The biggest gaps: housing instability (−21.9%) and transportation need (−17.0%).
- **Mental health diagnoses are the highest-risk cluster:** Emotional-state symptoms, major depression, bipolar disorder, and alcohol-related disorders combine high social barrier rates, high 30-day ED return rates, and low follow-up — making them the clearest targets for intervention.

## Recommendation
Use social-barrier screening as a **discharge navigation trigger**: schedule follow-up before the patient leaves, verify transportation and medication access, and assign proactive outreach for flagged patients — prioritizing housing and transportation barriers and the high-risk mental health diagnosis cluster.

---

**Data:** Stormont Vail Health EHR · UW County Health Rankings · ICD-10 / Elixhauser Comorbidity Scale
