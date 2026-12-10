# Top Thirty Chronic Condition - Example Visit Templates

Visit guides for the **30 chronic conditions** tracked by the CMS Chronic Conditions Data Warehouse (CCW). 

**[View Visit templates Online →](https://patrickrutledge.github.io/designed_visits/)**

Part of a set of open primary care references. See [Related references](#related-references).

---

## What's in each visit template

Each condition opens into a card with these tabs:

| Tab | Content |
|---|---|
| **Clinical monitoring** | The monitoring schedule (labs, imaging, exam, functional surveys) by frequency, from CMID monitoring |
| **Billing & providers** | E/M, care management and add-on codes that typically apply, and clinician by scope of practice |
| **Care cascade** | The orders, referrals, follow-up scheduling and program enrollment with triggers |
| **Note template** | An example structured HPI, targeted ROS, focused exam, and assessment and plan for the condition |
| **Care-plan tasks** | Scope of practice for provider, RN, MA and care manager, with the related codes |
| **Medicare preventive** | The Medicare preventive services that apply to the condition. |
| **Source notes** | Where guidelines disagree, guideline currency and other notes carried over from CMID monitoring |

Each card header also shows the condition's ICD-10 family, CCW prevalence rank, the associations behind the recommendations, and typical follow-up.

## Conditions covered

All 30 CCW conditions, ordered by prevalence rank (2022 data):

1. Hypertension
2. Hyperlipidemia
3. Rheumatoid arthritis / osteoarthritis
4. Benign prostatic hyperplasia
5. Diabetes mellitus (type 2)
6. Cataract
7. Ischemic heart disease
8. Anemia
9. Hypothyroidism
10. Depression / bipolar / mood disorders
11. Chronic kidney disease
12. Glaucoma
13. Atrial fibrillation and flutter
14. COPD
15. Heart failure
16. Osteoporosis
17. Prostate cancer
18. Non-Alzheimer's dementia
19. Breast cancer (female)
20. Asthma
21. Stroke / TIA
22. Alzheimer's disease
23. Parkinson's disease
24. Colorectal cancer
25. Acute myocardial infarction
26. Pneumonia (all-cause)
27. Lung cancer
28. Hip / pelvic fracture
29. Endometrial cancer
30. Urologic cancer (bladder and renal cell)

A companion page, [CMS 30 chronic conditions prevalence](https://patrickrutledge.github.io/designed_visits/cms_30_chronic_conditions_prevalence.html), ranks the conditions by 2022 Medicare fee-for-service prevalence (CCW Table B.2.a, April 2024).

## How content is sourced

- **Clinical monitoring** comes from [CMID monitoring](https://github.com/PatrickRutledge/topthirty), which footnotes every recommendation and follows a fixed order of authority: CMS and federal agencies first, then specialty societies, then disease foundations.
- **Medicare preventive services** come from [Preventive services](https://github.com/PatrickRutledge/preventative_services), based on the CMS Medicare Preventive Services chart (MLN006559, October 2026).
- **Billing framework** follows the 2026 CMS rules for office visits, the visit-complexity add-on, and chronic and principal care management.

## Who it's for

- **Physicians, NPs and PAs** running condition-focused chronic-care visits
- **Nurses, MAs and care managers** who prepares visits, closes care gaps and runs CCM or PCM programs
- **Practice administrators and quality leads** standardizing visit workflows, templates and staffing roles
- **Health-IT and EHR teams** building visit templates, order sets and health maintenance rules
- **Educators and trainees** learning how a chronic-care visit is structured from start to finish

## How to use it

- **Search** by condition, ICD-10 family, monitoring item, task or keyword.
- **Filter by category**: cardiovascular, metabolic, musculoskeletal, mental health, neurologic, renal, respiratory, ophthalmic or cancer.
- **Open a card** and move through the tabs in visit order: monitoring, billing, cascade, note, tasks, preventive services.
- **Print** for huddles, onboarding or a clinic binder. Printing expands every tab.

The reference is a single self-contained `index.html` with no build step. Open it locally or browse the published page.

## Currency and revision history

**Last revised: November 2026.**

Monitoring content was updated with the November 2026 CMID revision, and each visit gained a "Medicare preventive" tab drawn from the October 2026 CMS chart. The notes, including what changed and what is still open, are in [CMID monitoring's revision record](https://github.com/PatrickRutledge/topthirty/tree/main/revisions/2026-11).

## Important notes

- **Reference, not advice.** This is a planning, education and documentation-support resource. It is not medical, legal or billing advice, a patient-specific order set, or a guarantee of coverage. Clinical decisions remain with the treating clinician.
- **Bill what you did.** Select E/M levels from the work actually performed and documented. Confirm CPT and HCPCS rules, NCCI edits, supervision, frequency, medical necessity, payer policy and local coverage before billing.
- **Don't copy forward.** The note templates are a structure, not content. Document only findings that were actually obtained.
- **Guidelines and coverage change.** Check the revision date above and the underlying source before relying on a specific recommendation or code.
- **CPT notice.** CPT® is a registered trademark of the American Medical Association. CPT codes and descriptions are copyright the American Medical Association. All rights reserved.

## Related references

| Reference | What it covers |
|---|---|
| **[CMID monitoring](https://github.com/PatrickRutledge/topthirty)** | Monitoring recommendations for the 30 CMS chronic conditions |
| **Visit templates** (this one) | Complete visit guides for the same 30 conditions, built on CMID monitoring |
| **[Preventive services](https://github.com/PatrickRutledge/preventative_services)** | All 32 Medicare preventive services with codes, care cascades and documentation templates |
| **[Screeners](https://github.com/PatrickRutledge/screeners)** | Validated screening instruments with billing and deployment protocols |
| **[Care-plan workflow](https://github.com/PatrickRutledge/care_plan)** | Care-plan processes anchored to CDA data |
| **[Chronos Archive](https://github.com/PatrickRutledge/chronic_histories)** | Synthetic patient records for training and testing |

## Feedback and corrections

Find an outdated recommendation, a billing change or an error? [Open an issue](https://github.com/PatrickRutledge/designed_visits/issues) with the condition, the tab and please include a source for the correction.

## License

Content is licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/): free for non-commercial use with attribution. For commercial use, contact [Aether Forge](https://aetherforge.us). CMS publications, cited guidelines and coding systems remain under their owners' terms.

## Support

If this reference is useful to you, you can [support it on Buy Me a Coffee](https://buymeacoffee.com/patrickrutledge).

---

Built by [Patrick Rutledge](https://github.com/PatrickRutledge) · [Aether Forge](https://aetherforge.us)
