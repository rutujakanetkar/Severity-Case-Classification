# Severity-Case-Classification
# Pharmacovigilance Case Classification & Severity Analysis (Task 4)

A structured pharmacovigilance evaluation of Adverse Drug Reactions (ADRs) classified by **Severity**, **Seriousness**, **Expectedness**, and **Clinical/Regulatory Impact** in accordance with **ICH E2A** and **ICH E2D** guidelines.

---

## 1. Pharmacovigilance Classification Framework (ICH E2A / E2D)

### A. Severity vs. Seriousness
* **Severity** measures the **clinical intensity** of an adverse event using CTCAE grading:
  * **Grade 1 (Mild):** Asymptomatic or mild symptoms; clinical or diagnostic observations only.
  * **Grade 2 (Moderate):** Minimal, local, or non-invasive intervention indicated.
  * **Grade 3 (Severe):** Medically significant but not immediately life-threatening; hospitalization indicated.
  * **Grade 4 (Life-threatening):** Urgent intervention indicated.
  * **Grade 5 (Fatal):** Death related to the adverse event.
* **Seriousness** is a **regulatory criterion** based on patient outcome. An ADR is classified as **Serious** if it meets at least one of the six ICH E2A criteria:
  1. Results in **death**
  2. Is **life-threatening** (immediate risk of death at the time of the event)
  3. Requires **inpatient hospitalization** or prolongation of existing hospitalization
  4. Results in **persistent or significant disability/incapacity**
  5. Is a **congenital anomaly / birth defect**
  6. Is an **Important Medical Event (IME)** that may jeopardize the patient or require medical/surgical intervention to prevent one of the outcomes above

### B. Expectedness (Listedness)
* **Expected (Listed):** The nature, severity, and frequency of the ADR are consistent with the applicable **Reference Safety Information (RSI)** (e.g., Summary of Product Characteristics [SmPC], US Prescribing Information [USPI], or Investigator's Brochure [IB]).
* **Unexpected (Unlisted):** The ADR is not documented in the RSI, or its specificity/severity exceeds what is described.

### C. Regulatory & Clinical Impact Matrix
| Seriousness | Expectedness (RSI) | Regulatory Classification | Reporting Timeline & Clinical Action |
| :--- | :--- | :--- | :--- |
| **Serious** | **Unexpected** | **SUSAR** (Suspected Unexpected Serious Adverse Reaction) | **Expedited Reporting:** 7 calendar days (fatal/life-threatening) or 15 calendar days (other serious); immediate clinical intervention & RSI update evaluation. |
| **Serious** | **Expected** | Serious Expected ADR | **Expedited / Periodic:** 15 calendar days (post-marketing serious) or aggregate reporting; manage acute patient risk and benefit-risk profile. |
| **Non-Serious** | **Unexpected** | Non-Serious Unlisted ADR | **Routine Periodic Reporting:** Included in PBRER/PSUR; monitor for emerging safety signals. |
| **Non-Serious** | **Expected** | Non-Serious Listed ADR | **Routine Periodic Reporting:** Included in PBRER/PSUR; symptomatic management or dose adjustment. |

---

## 2. Core Task 4 Case Classification Table

| Case ID | Suspected Drug | Adverse Drug Reaction (ADR) | Severity (CTCAE) | Seriousness (ICH E2A) | ICH Seriousness Criterion | Expectedness (RSI) | Regulatory Category | Reporting Timeline | Clinical Impact & Management Action |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **CASE-01** | **Amoxicillin** | Skin rash, itching | Mild (Grade 1) | **Non-Serious** | None | **Expected** | Non-Serious Listed ADR | Routine Periodic (PBRER/PSUR) | **Low Impact:** Common benign hypersensitivity; rule out anaphylaxis, discontinue if progressive, treat with oral antihistamines. |
| **CASE-02** | **Ibuprofen** | Gastrointestinal bleeding requiring hospitalization | Severe (Grade 3) | **Serious** | Inpatient Hospitalization | **Expected** | Serious Expected ADR | Expedited (15 Calendar Days) | **High Impact:** Known NSAID mucosal ulceration; immediately stop NSAID, initiate IV proton pump inhibitor & endoscopic evaluation. |
| **CASE-03** | **Metformin** | Lactic acidosis | Life-Threatening (Grade 4) | **Serious** | Life-Threatening / IME | **Unexpected** | **SUSAR** | Expedited (7 Calendar Days) | **Critical Impact:** High-mortality metabolic emergency; immediate cessation, ICU supportive care, bicarbonate/hemodialysis as needed. |
| **CASE-04** | **Atorvastatin** | Elevated liver enzymes (mild, asymptomatic) | Mild (Grade 1) | **Non-Serious** | None | **Unexpected** | Non-Serious Unlisted ADR | Routine Periodic (PBRER/PSUR) | **Low-Moderate Impact:** Transaminases <3× ULN without bilirubin elevation (not Hy's Law); continue with LFT re-check in 4–6 weeks. |
| **CASE-05** | **Amlodipine** | Ankle edema | Mild (Grade 1) | **Non-Serious** | None | **Expected** | Non-Serious Listed ADR | Routine Periodic (PBRER/PSUR) | **Low Impact:** Dose-dependent precapillary arteriolar dilation; manage via dose reduction or adding an ACEi/ARB. |

---
## 3. Core Case Summary Metrics

| Classification Metric | Case Count | Case IDs |
| :--- | :---: | :--- |
| **Total Evaluated Cases** | **5** | CASE-01 to CASE-05 |
| **Serious Cases** | **2** | CASE-02, CASE-03 |
| **Non-Serious Cases** | **3** | CASE-01, CASE-04, CASE-05 |
| **Expected (Listed) Cases** | **3** | CASE-01, CASE-02, CASE-05 |
| **Unexpected (Unlisted) Cases** | **2** | CASE-03, CASE-04 |
| **SUSARs (Serious + Unexpected)** | **1** | CASE-03 |

---

## 4. Extended Multi-Case Evaluation (All 6 ICH Seriousness Criteria)

| Case ID | Suspected Drug | Adverse Drug Reaction (ADR) | Severity (CTCAE) | Seriousness (ICH E2A) | ICH Seriousness Criterion | Expectedness (RSI) | Regulatory Category | Clinical Impact & Management Action |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **CASE-06** | **Lisinopril** | Acute laryngeal angioedema with airway compromise | Life-Threatening (Grade 4) | **Serious** | Life-Threatening / Hospitalization | **Expected** | Serious Expected ADR | **Critical Impact:** Bradykinin-mediated airway swelling; emergency airway protection, permanent ACEi contraindication. |
| **CASE-07** | **Isotretinoin** | Fetal craniofacial and cardiac malformation | Severe (Grade 3) | **Serious** | Congenital Anomaly / Birth Defect | **Expected** | Serious Expected ADR | **Critical Impact:** Known human teratogen; audit Pregnancy Prevention Program compliance & maternal-fetal follow-up. |
| **CASE-08** | **Investigational Drug X** | Acute optic neuritis causing permanent visual field loss | Severe (Grade 3) | **Serious** | Persistent / Significant Disability | **Unexpected** | **SUSAR** | **High Impact:** Unlisted neuro-ophthalmic toxicity; discontinue study drug, urgent ophthalmology consult, notify IRB/regulators (15-day expedited). |
| **CASE-09** | **Warfarin** | Massive intracranial hemorrhage resulting in patient death | Fatal (Grade 5) | **Serious** | Results in Death | **Expected** | Serious Expected ADR | **Fatal Outcome:** Anticoagulant-associated CNS bleed; review INR monitoring logs and concomitant drug interactions. |
| **CASE-10** | **Carbamazepine** | Stevens-Johnson Syndrome (SJS) requiring urgent inpatient care | Severe (Grade 3) | **Serious** | Important Medical Event (IME) / Hospitalization | **Expected** | Serious Expected ADR | **Critical Impact:** Severe mucocutaneous reaction; immediate drug cessation and HLA-B*1502 pharmacogenomic review. |

---

## 5. Clinical Rationale for Core Cases

* **CASE-01 (Amoxicillin — Skin rash, itching):** Classified as **Non-Serious / Expected**. Uncomplicated maculopapular rashes without mucosal involvement or systemic symptoms (no DRESS/SJS) do not threaten life or require inpatient admission.
* **CASE-02 (Ibuprofen — GI bleeding requiring hospitalization):** Classified as **Serious / Expected**. Although NSAID-induced upper GI bleeding is documented in the SmPC (Expected), inpatient admission automatically triggers **Serious** classification under ICH E2A.
* **CASE-03 (Metformin — Lactic acidosis):** Classified as **Serious / Unexpected (SUSAR)**. Because it is life-threatening and unlisted in the reference safety document for the case, it requires immediate unblinding (if blinded) and **7-day expedited regulatory reporting**.
* **CASE-04 (Atorvastatin — Mild elevated liver enzymes):** Classified as **Non-Serious / Unexpected**. Mild, isolated transaminase elevations without jaundice or coagulopathy do not meet IME criteria and are managed conservatively with scheduled hepatic panel monitoring.
* **CASE-05 (Amlodipine — Ankle edema):** Classified as **Non-Serious / Expected**. Peripheral edema is a benign, dose-related pharmacological effect of dihydropyridine calcium channel blockers affecting adherence rather than patient survival.
*
