# Questions for the data providers (PRJ749 ONK FFPE August matrix)

Draft. Priority: **High** = changes how the data are interpreted; **Medium** = affects a mapping or flag; **Low** = housekeeping. Sample numbers are given as 26-07xxx; each donor event appears twice (two aliquots).

## Sheet 1) Sample, Donor, Histology

**1.1 [High]** What exactly does the Event Name ("1P-Init Diag", "1P-1st Prog", "1P-4th Prog") represent: the time the tissue was collected, the date of first clinical diagnosis, or the first pathological diagnosis? Is the sample always collected at the procedure that established the diagnosis for that event?

- Why we ask: The dictionary says the event describes whether tissue was taken at the time of initial diagnosis or at a progression. But several "Init Diag" samples have systemic therapy that started before the sample was collected (negative days in sheet 6), and one has a "(pre)" drug comment. It is unclear how "initial diagnosis" relates to these earlier treatments.
- Where: E04187 (26-07621/22), F05371 (26-07663/64), B08538 (26-07655/56), D08053 (26-07661/62), B07177 (26-07637/38)
- Working assumption until answered: Event Name = stage of disease course at which the tissue was taken; the clinical diagnosis may predate the sample.

**1.2 [High]** Is the date of first diagnosis (clinical or pathological) available for each donor? Can you provide days from first diagnosis to sample collection?

- Why we ask: No field gives the date of first diagnosis. All "Days to ..." fields in sheets 4-6 are measured from the sample collection date, so the treatment timeline cannot be placed relative to diagnosis.
- Where: All donors
- Working assumption until answered: Everything is anchored to the sample collection date.

**1.3 [High]** Please confirm that the sample collection date equals the procedure date for every sample (Days to Procedure Date = 0 in sheet 1) and that all "Days to ..." fields in sheets 4, 5 and 6 are measured from that same date.

- Why we ask: Sheet 1 shows Days to Procedure Date = 0 for all 54 samples, but sheet 4 has no 0-day procedure for D08053 or B02199, and B08536 is UNK.
- Where: All donors; see 4.1
- Working assumption until answered: Day 0 = sample collection = diagnostic/resection procedure.

**1.4 [Medium]** Is "Site of Tissue" always the true anatomical site of the sampled specimen? Several values are not anatomical or are not the primary organ.

- Why we ask: "melanoma" is a diagnosis, not a site; "Chest wall" (kidney cancer), "LEFT ADRENAL GLAND" (lung cancer) and "Lymph Node"/"Inguinal node" (melanoma) appear to be metastatic sites.
- Where: F04168 (26-07667/68: "melanoma"); B02199; E04355; B05541 ("Lymph Node", region not given); B04758
- Working assumption until answered: For F04168 we treat the sample as the primary skin lesion (excisional biopsy, pT4b); other values taken literally.

**1.5 [Medium]** For melanoma donors, was the primary cutaneous? Specifically: is "Trunk including anal margin and perianal skin" (B05541) cutaneous or anal/mucosal melanoma, and what is the lymph node region for "Lymph Node"?

- Why we ask: Cutaneous versus mucosal melanoma are different diseases in the ontology; the site text alone does not settle it.
- Where: B05541 (26-07631/32), B04758 (26-07629/30), F04168 (26-07667/68)
- Working assumption until answered: Cutaneous melanoma (inferred from skin site).

**1.6 [Medium]** What does "Site of Primary (Histology)" describe: the site of the primary tumour or of the specimen? Values mix organ and side ("Right kidney"), lobe codes ("RUL", "RLL") and skin regions.

- Why we ask: The field format is inconsistent, so it is unclear whether it describes the origin of the cancer or where the specimen came from.
- Where: All donors
- Working assumption until answered: Treated as the site of the primary tumour.

**1.7 [Medium]** For D08053 (urothelial carcinoma, Site of Primary (Event) = RENL, sample from "right kidney"): which site is the primary - renal pelvis, ureter or kidney? Which procedure produced the sample?

- Why we ask: Sheet 4 lists a left renal mass with stent and a right distal ureteral tumour, but the sample is labelled right kidney.
- Where: D08053 (26-07661/62)
- Working assumption until answered: Renal pelvis urothelial carcinoma (inferred).

**1.8 [Medium]** B08536: which histology is correct, "papillary renal cell carcinoma" (sheet 1) or "eosinophilic renal cell carcinoma" (sheet 4 comment)? Clinical M is N/A - is it M0 or unknown?

- Why we ask: The two sheets disagree on histology.
- Where: B08536 (26-07657/58)
- Working assumption until answered: Sheet 1 (papillary RCC).

**1.9 [Medium]** B02199 (1P-4th Prog, chest wall sample): Site(s) of Disease lists only PRIM while Clinical M is M1. How is Site(s) of Disease populated for progression events, and what does PRIM mean here?

- Why we ask: Chest wall sample from a kidney cancer donor with M1 disease, but no metastatic site is listed.
- Where: B02199 (26-07627/28)
- Working assumption until answered: Chest wall = metastatic site.

**1.10 [Low]** Each donor event appears twice with identical clinical data and the same Parent Sample Number. Are these two aliquots of the same tumour block, and can the clinical fields be treated as shared?

- Why we ask: Duplicated rows throughout sheets 1 and 3-6.
- Where: All donors
- Working assumption until answered: Duplicates = aliquots of one tumour; collapsed to one record per donor.

**1.11 [Low]** Please confirm the placeholders used: 999.99 (tumour size), 99999 (unknown numeric values) and "N/A" versus blank.

- Why we ask: B02199 has tumour size 999.99; 99999 is used for ages, years stopped and total dose.
- Where: B02199 and other sheets
- Working assumption until answered: 999.99 and 99999 = unknown.

**1.12 [Low]** Please confirm the final classification for the mixed-subtype lung tumour "Adenocarcinoma, mixed subtype (invasive moderately differentiated adenocarcinoma (20%) and the remaining (80%) in situ lepidic mucinous adenocarcinoma)": is this classified as invasive adenocarcinoma and do pT3/N1 apply to it?

- Why we ask: The text describes a mostly in situ tumour but the stage is T3, N1.
- Where: 26-07635/36 (donor B05829)
- Working assumption until answered: Invasive lung adenocarcinoma.

## Sheet 2) Patient History

**2.1 [Medium]** B08538: the sign/symptom reads "Decreased GFP which led to investigations". Is GFP a typo for GFR (kidney function)? Does the donor have a history of kidney disease, autoimmune disease or another condition that could explain the systemic therapy record (rituximab)?

- Why we ask: Rituximab is not a treatment for clear cell renal cell carcinoma; the patient history shows no other cancer.
- Where: B08538 (26-07655/56)
- Working assumption until answered: Rituximab was probably not cancer therapy.

**2.2 [Medium]** "Other Cancer" is UNK for several donors. Does UNK mean not collected or truly unknown? In particular, B04758 (male, melanoma) has carboplatin/paclitaxel under an ovarian-named regimen: any prior or other cancer?

- Why we ask: Many fields are UNK for B02199, B04758 and B05541.
- Where: B02199, B04758 (26-07629/30), B05541 (26-07631/32)
- Working assumption until answered: UNK = not collected.

**2.3 [Low]** Are prior treatments (before the event) recorded anywhere for donors with "Other Cancer = NO", such as therapy for the same cancer started before sample collection?

- Why we ask: Only the "Prior Treatment for Cancer 1" column exists, and it is empty.
- Where: All donors
- Working assumption until answered: Not recorded.

**2.4 [Low]** What do the 99999 values in No. Years Stopped / Pack Years mean, and what units apply?

- Why we ask: B06930 has 99999 in No. Years Stopped.
- Where: B06930
- Working assumption until answered: 99999 = unknown.

## Sheet 3) Family History

**3.1 [Medium]** Several Cancer Type values are free text and not in the code list of the data dictionary: "Gyne cancer, NOS", "Endometrial cancer", "Glioblastoma", "Cholangiocarcinoma". Can you provide the coded value (or the intended site) for each?

- Why we ask: The dictionary lists a fixed set of codes (ANAL, BLAD, ..., CNOS).
- Where: E04187 (26-07621/22), donors with Endometrial cancer, Glioblastoma (B06497), Cholangiocarcinoma
- Working assumption until answered: Mapped by name to the closest ontology term.

**3.2 [Medium]** "MELA,RENL" (donor F04168) holds two cancers in one record. Did one relative have both cancers, or are two relatives merged into one row?

- Why we ask: The dictionary says a separate record is used for each family member.
- Where: F04168 (26-07667/68)
- Working assumption until answered: Split into two diseases for the same donor.

**3.3 [Medium]** URTH is defined as "Urethral or Penal [sic]" and RENL as "Renal and Ureter". For the family records using these codes, can you specify the exact site (urethra vs penis; kidney vs ureter)?

- Why we ask: D08053's maternal aunt has URTH (age 51); a woman cannot have penile cancer, so urethra is inferred, but the code does not say it.
- Where: D08053; B07831 (mother RENL)
- Working assumption until answered: URTH = urethra; RENL = kidney.

**3.4 [Medium]** When a donor has no family history rows, does that mean no family history of cancer, or not collected? Only 15 of 27 donors have rows.

- Why we ask: Absence of rows is ambiguous.
- Where: Donors without rows in sheet 3
- Working assumption until answered: Absent = unknown, not negative.

**3.5 [Low]** The Approx. Age at Diagnosis is the placeholder 99999 in 68 of 84 rows. Is any age information available?

- Why we ask: Only 16 rows hold a real age.
- Where: Sheet 3
- Working assumption until answered: 99999 = unknown.

**3.6 [Low]** The dictionary lists a "Family History Comments" field but the sheet has no such column. Is it available?

- Why we ask: Missing column.
- Where: Sheet 3
- Working assumption until answered: Not available.

## Sheet 4) Surgery

**4.1 [High]** Which procedure produced each sample? Sheet 1 says Days to Procedure Date = 0 for every sample, but sheet 4 has no procedure at day 0 for D08053 (-503, -468, +169, +302) or B02199 (-1066 only).

- Why we ask: The surgery list and the sample's own procedure do not agree for these donors.
- Where: D08053 (26-07661/62), B02199 (26-07627/28)
- Working assumption until answered: Sheet 1's Days to Procedure Date = 0 is correct.

**4.2 [High]** D08053: a bladder diagnostic biopsy is dated +169 days (after the sample) and a pelvic excision with a titanium cage and cemented stem at +302 days. Are these procedures for the same cancer (e.g. skeletal disease), and why is the diagnostic biopsy after the sample?

- Why we ask: Dates do not follow a clear diagnostic order; the pelvic excision looks like surgery for bone disease. Sheet 1 shows skeletal progression.
- Where: D08053
- Working assumption until answered: Unrelated or later procedures for the same cancer.

**4.3 [Medium]** B02199 (1P-4th Prog): only a metastatic lung resection at -1066 days is recorded. Where are the nephrectomy and the surgery that produced the chest wall sample?

- Why we ask: The kidney primary surgery and the sample procedure are not listed.
- Where: B02199
- Working assumption until answered: Surgery list incomplete.

**4.4 [Medium]** B08536: Days to Procedure Date is UNK; two procedures are listed (RN002 and RN003). What is RN002, and what are the dates?

- Why we ask: The dictionary-based dates cannot be evaluated; also see 1.8 on histology.
- Where: B08536 (26-07657/58)
- Working assumption until answered: Dates unknown.

**4.5 [Medium]** Only 6 of 27 donors have surgery records, yet sheet 1 lists the procedure as RESECT for most samples. Are the missing surgery records not collected, or unavailable?

- Why we ask: Coverage looks partial.
- Where: 21 donors without surgery rows
- Working assumption until answered: Surgery list is incomplete.

## Sheet 5) Radiotherapy

**5.1 [Medium]** B08132: dose per fraction is 27 Gy for 3 fractions, but the total dose is 20 Gy (3 x 27 would be 81 Gy). Which values are correct and what are the units (cGy)? What site is "OTH"?

- Why we ask: The values are inconsistent. The treatment is adjuvant, starting day 823 after the sample.
- Where: B08132 (26-07653/54)
- Working assumption until answered: Dose fields unreliable.

**5.2 [Medium]** B08536: Site is "PALL" (a value from the Intent list), intent is ADJV, dose per fraction 28 Gy x 2, total dose 99999, days N/A, reason NOT EVAL. Please clarify the site, whether it was adjuvant or palliative, whether it was administered, and the dates.

- Why we ask: Several fields conflict or are placeholders.
- Where: B08536 (26-07657/58)
- Working assumption until answered: Treatment details unknown.

**5.3 [Low]** Only 2 donors have radiotherapy records. Does absence mean no radiotherapy or not collected?

- Why we ask: Coverage is unclear.
- Where: Donors without RT rows
- Working assumption until answered: Absent = unknown.

## Sheet 6) Systemic Therapy

**6.1 [High]** Please define the "(pre)" and "(post)" tags in Systemic Regimen Comments. Are they relative to the sample collection date? How long before/after?

- Why we ask: Used in comments like "Pazopanib (pre), Nivolumab (post)"; no dates are given.
- Where: B07177 (26-07637/38), B06930 (26-07639), B02199 (26-07627/28)
- Working assumption until answered: (pre) = before the sample; (post) = after.

**6.2 [High]** For records with Days to Start Date = N/A or blank, please provide the start date (days from sample) or confirm the timing. 38 records are N/A and 2 are blank.

- Why we ask: Without dates we cannot tell if a drug was given before or after the sample. Comments such as "Post progression" suggest after.
- Where: B04311 (nivolumab), B05829 (nivolumab, pemetrexed), B06497 (nivolumab), B06439 (nivolumab, cabozantinib), B06930, B07177, B02199, B07534, B08536
- Working assumption until answered: "Post progression" and (post) = after the sample; others unknown.

**6.3 [High]** Why were some treatments started before the sample was collected at an "Init Diag" event (neoadjuvant therapy, treatment before surgery)? Please confirm that pre-surgical systemic therapy is expected within an "Init Diag" event.

- Why we ask: E04187: sunitinib -472 to -247 and nivolumab -169 to 218. F05371: nivolumab -11 to 126 ("Neo and adjuvant therapy"). B08538: rituximab -203 to -191. D08053: gemcitabine and cisplatin -272 to -251.
- Where: E04187, F05371, B08538, D08053
- Working assumption until answered: Treatment before the sample = neoadjuvant or upfront systemic therapy.

**6.4 [High]** How reliable is the Intent field (ADJV, NEOADJV, OTH, UNK) and what is it relative to? D08053's gemcitabine and cisplatin are labelled ADJV but started 272 days before the sample.

- Why we ask: Adjuvant therapy should follow surgery. Most records use OTH or UNK.
- Where: D08053 (26-07661/62)
- Working assumption until answered: Intent labels are not reliable; use the days.

**6.5 [Medium]** B08538: was rituximab (2 cycles, -203 to -191 days, intent NEOADJV) given for the renal cell carcinoma or for another condition? Is the second record, "Treatment not recommended/not indicated" (agent N/A), a different statement about the same donor?

- Why we ask: Rituximab has no role in clear cell RCC. The timing resembles a two-dose course for a kidney or immune condition.
- Where: B08538 (26-07655/56)
- Working assumption until answered: Probably non-oncologic; not annotated.

**6.6 [Medium]** Regimen names refer to other cancers: B04758 (male, melanoma) has "PACLITAXEL & CARBO AUC5 IN OVARI" (day 195 to 463, 10 cycles); B05541 has "ONCR MULTI Carboplatin Paclitaxe". Are these order-set names, and were the drugs actually given for melanoma?

- Why we ask: The regimen names do not match the disease. Carboplatin plus paclitaxel is plausible in melanoma.
- Where: B04758 (26-07629/30), B05541 (26-07631/32)
- Working assumption until answered: Order-set names; drugs were given.

**6.7 [Medium]** B05551: "AGS-16C3F Study" with regimen "zzONCT GU AGS 15-3 Renal AGS-16C" (day 517 to 563, 2 cycles). Did the donor receive the study drug AGS-16C3F or was this a randomized trial where the arm may have been the comparator? Which arm?

- Why we ask: The agent field names a study, not a drug.
- Where: B05551 (26-07633/34)
- Working assumption until answered: Treated with AGS-16C3F.

**6.8 [Medium]** "Interferon Alfa (Intron A)": is the product interferon alfa-2b? Please confirm the formulation.

- Why we ask: Needed to choose a specific compound.
- Where: B05541 (26-07631/32), F04168 (26-07667/68)
- Working assumption until answered: Interferon alfa-2b.

**6.9 [Medium]** Both pembrolizumab and lenvatinib appear under B08536 for adjuvant (21 cycles) and neoadjuvant (4 cycles) intents, all with Days to Start Date N/A. Please provide the dates.

- Why we ask: The adjuvant part would be after the sample; the neoadjuvant part before.
- Where: B08536 (26-07657/58)
- Working assumption until answered: Adjuvant part = after the sample.

**6.10 [Medium]** B07534: pembrolizumab is listed with no comment, intent UNK and Days to Start Date N/A. When was it given relative to the sample?

- Why we ask: Timing cannot be inferred.
- Where: B07534 (26-07649/50)
- Working assumption until answered: Unknown.

**6.11 [Medium]** Please confirm the data-entry errors: "Carbozantinib" (B05551), "Sinitinib" (B06930 comment), and the comment "chemo given post progression" on pembrolizumab (F04168).

- Why we ask: These look like typos or comment mismatches.
- Where: B05551, B06930, F04168
- Working assumption until answered: Cabozantinib, sunitinib; comment mismatch.

**6.12 [Low]** Are supportive (non-anticancer) drugs such as filgrastim and zoledronic acid expected in this table, and is the list of supportive drugs complete?

- Why we ask: They appear alongside cancer drugs.
- Where: B05541, B07500
- Working assumption until answered: Included as recorded.

**6.13 [Low]** Some records have an End Date N/A with Reason for Discontinuation = DEATH, or are marked as ongoing. Can you provide the dates?

- Why we ask: Needed to know the full treatment period.
- Where: B07500 (nivolumab, zoledronate), E04024 (nivolumab, ongoing)
- Working assumption until answered: Not available.

## Sheet 7) Toxicities

**7.1 [Medium]** The sheet states "NO TOXICITY DATA AVAILABLE". Is toxicity data not collected, or not yet provided? Please share it if it exists.

- Why we ask: Sheet 6 lists discontinuation due to TOXICITY for B06527 (pazopanib), F05371 (nivolumab), F04255 (pazopanib and sunitinib).
- Where: Sheet 7; B06527, F05371, F04255
- Working assumption until answered: No toxicity data available.

**7.2 [Low]** For records with Reason for Discontinuation = TOXICITY, can you describe the toxicity and grade?

- Why we ask: This would explain the stopped treatments.
- Where: B06527, F05371, F04255
- Working assumption until answered: Unknown.
