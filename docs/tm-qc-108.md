# TM-QC-108 — Organic Impurities in Fluconazole by HPLC

**Fictitious Labs Inc.** · Version 1.1 · Effective 2026-12-04 · Owner: Quality Control

## 1. Purpose

This method determines the organic impurities in fluconazole — Related Compounds A, B, and C — by high-performance liquid chromatography, executing the test of the current USP Fluconazole monograph. The laboratory maintains this method as its reference HPLC method for the Waters Alliance platform: it is the method used to demonstrate platform performance and to train analysts on impurity testing.

## 2. Principle

Fluconazole and its related compounds are separated on a C18-type column (L1 packing) under isocratic conditions and detected by UV absorbance at 260 nm. Each related compound is quantified against the fluconazole peak of the standard solution, whose concentration is set at a known fraction of the sample concentration.

## 3. Definitions

- **Related Compound A, B, C:** the named fluconazole impurities of the USP monograph, each available as a reference standard.
- **Suitability solution:** the standard solution, used for the system suitability evaluation of section 5.

## 4. Parameters

| Item | Value |
| --- | --- |
| LC system | Waters Alliance HPLC system with UV detector, operated per SOP-QC-017 |
| Column | XSelect HSS T3, 3.5 µm, 4.6 mm × 150 mm (L1 packing) |
| Mobile phase | Water and acetonitrile, 80:20 |
| Flow rate | 0.5 mL/min |
| Column temperature | 40.0 °C |
| Sample temperature | 10.0 °C |
| Detection | 260 nm |
| Injection volume | 20.0 µL |
| Standard solution | 10 µg/mL each of fluconazole, Related Compound A, Related Compound B, and Related Compound C, in mobile phase |
| Sample solution | 3 mg/mL fluconazole in mobile phase |
| Reporting precision | Two decimal places (percent), per SOP-QA-002 |

## 5. System suitability

Using five injections of the suitability solution:

1. Resolution between the fluconazole peak and the nearest related compound peak is ≥ 2.0.
2. Tailing factor of the fluconazole peak is ≤ 2.0.
3. The relative standard deviation of the fluconazole peak areas is ≤ 2.0%.

A run that does not meet every criterion in this section yields no reportable result.

## 6. Procedure

### 6.1 Prepare the mobile phase

1. Measure 800 mL of water and 200 mL of acetonitrile into a clean 1 L reservoir.
2. Mix thoroughly. The system's in-line degasser degasses the mobile phase in use; no separate degassing step is required.

### 6.2 Prepare the standard solution (10 µg/mL of each compound)

1. Weigh 10.0 mg of fluconazole reference standard into a 100 mL volumetric flask. Dissolve in mobile phase and dilute to volume. This is stock solution F (100 µg/mL).
2. Repeat step 1 separately for Related Compound A, Related Compound B, and Related Compound C, giving stock solutions A, B, and C (100 µg/mL each).
3. Pipet 10.0 mL of each stock solution into a single 100 mL volumetric flask and dilute to volume with mobile phase. This is the standard solution, 10 µg/mL of each compound. It is also the suitability solution.

### 6.3 Prepare the sample solution (3 mg/mL)

1. Weigh 150.0 mg of the fluconazole material into a 50 mL volumetric flask.
2. Add mobile phase, sonicate if needed until dissolved, and dilute to volume with mobile phase.

### 6.4 Load the vials

1. Transfer a portion of the standard solution to one autosampler vial and a portion of the sample solution to a second vial. Cap both vials.
2. Label each vial with the solution identity and preparation date, and record both identities in the run record.
3. Load the vials into the sample carousel and note their positions for the sample set.

### 6.5 Set up and equilibrate the system

1. Prepare the system per SOP-QC-017, with the column of section 4 installed.
2. Set the instrument method to the conditions of section 4 and equilibrate with mobile phase until the baseline at 260 nm is stable and system pressure is steady.

### 6.6 Run the sequence

1. Build the sample set in Empower in this order: five injections of the standard (suitability) solution, then one injection of the sample solution, each 20.0 µL from its loaded vial.
2. Start the run. After the five suitability injections complete, evaluate system suitability against section 5 before the sample result is used.
3. If any criterion of section 5 fails, stop: the sample injection is not reportable. Record the failure in the run record, correct the cause, and repeat the sequence from step 1 of this section.

### 6.7 Process the results

1. Process the run in Empower with the processing method. Integrate the fluconazole peak and each related compound peak in the standard and sample chromatograms.
2. Identify each related compound peak in the sample chromatogram by its retention relative to the fluconazole peak, matched against the standard chromatogram.
3. Record all peak areas on the raw data record.

## 7. Result and reporting

For each related compound:

% impurity = (A_imp ÷ A_std) × (C_std ÷ C_sample) × 100

where A_imp is the related compound peak area in the sample solution, A_std is the fluconazole peak area in the standard solution (mean of the suitability injections), C_std is 0.010 mg/mL, and C_sample is 3.0 mg/mL. Total impurities are the sum of the individual related compounds. Report each result to two decimal places per SOP-QA-002. Record per SOP-QA-001.

Acceptance of the reported results is per the current USP Fluconazole monograph. This method states no acceptance criterion for the material.

## 8. References

- SOP-QA-001, Good Documentation Practices
- SOP-QA-002, Reporting Numerical Values
- SOP-QC-003, Analytical Procedure Validation
- SOP-QC-017, Operation of the Waters Alliance HPLC System with Empower
- USP Fluconazole monograph, current edition
- USP General Chapter <621>, Chromatography

## 9. Revision history

- v1.0 (2026-12-04): Initial issue.
- v1.1 (2026-12-04): Procedure expanded from summary to executable steps: mobile phase and solution preparations with quantities, vial loading, sample-set construction, suitability failure path, and the result formula set out with its terms defined. No conditions or criteria changed.
