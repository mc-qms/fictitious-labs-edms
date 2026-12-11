# SOP-QC-017 — Operation of the Waters Alliance HPLC System with Empower

**Fictitious Labs Inc.** · Version 1.1 · Effective 2026-12-04 · Owner: Quality Control

## 1. Purpose

Establish how the Quality Control laboratory's Waters Alliance HPLC systems are prepared, operated under Empower control, shut down, and stored, so that every chromatographic run starts from the same known system state.

## 2. Scope

Applies to the Waters Alliance separations modules and their detectors in the Quality Control laboratory, operated under Empower 3 control, for every test method that runs on the platform, including TM-QC-103 and TM-QC-108. This procedure governs the system, not the analysis: method conditions, system suitability criteria, and result calculations are stated in each test method, and acceptance criteria are stated in the governing specification or compendial monograph.

## 3. Responsibilities

- **QC Analyst**
    - Prepare the system, solvents, and column; perform priming, System Prep, and equilibration; build and run sample sets in Empower; and record the run.
- **QC Management**
    - Review the run record and the processed results before results are reported.

## 4. Definitions

- **Dry prime:** drawing solvent through a dry solvent line to displace air before the line is connected to the pump's proportioning valve path.
- **Wet prime:** pumping solvent through a wetted line at a set flow rate for a set time to displace the previous solvent and any remaining air.
- **System Prep:** the separations module's automated routine that primes the seal wash and needle wash, washes the needle, and purges the sample loop before a run.
- **Instrument method:** the Empower method that holds the system's operating settings — flow rate, solvent composition, temperatures, injection volume, run time, and detector wavelength.
- **Method set:** the Empower grouping that binds an instrument method to its processing and report methods so a run acquires and processes together.
- **Sample set:** the Empower run list — which vials are injected, in what order, under which method set.

## 5. Procedure

### 5.1 Startup and inspection

1. Confirm the separations module, detector, and column compartment are powered on and the module's start-up diagnostics have completed without error.
2. Inspect the solvent lines, fittings, and detector flow cell for leaks or salt deposits. Do not start a run on a leaking system; record the leak and notify QC Management.
3. Confirm each solvent reservoir holds enough of the correct solvent for the planned run, and that the seal wash and needle wash reservoirs are filled.
4. Confirm the waste container has capacity for the run.

### 5.2 Priming and System Prep

1. When a solvent line is dry or a solvent has been changed, dry prime the line until solvent flows without air.
2. Wet prime each line the run will use, at the flow rate and duration set in the instrument method or the manufacturer's guide.
3. Run System Prep before the first injection of a run.
4. If pressure fluctuates or air is suspected during a run, stop the run, re-prime the affected line, and repeat System Prep before restarting. Record the interruption in the run record.

### 5.3 Column installation and conditioning

1. Install the column the test method specifies, in the flow direction marked on the column, and confirm the fittings are seated before pressurizing.
2. Condition a new or stored column with the conditioning solvent and duration its certificate or the test method states, at a reduced flow rate, before equilibrating with mobile phase.
3. Equilibrate the installed column with mobile phase at the method flow rate until the detector baseline is stable and system pressure is steady.

### 5.4 Running under Empower

1. Open the project for the work in Empower and confirm the instrument method matches the test method's stated conditions before building the run. A mismatch is corrected in the instrument method, never by editing the test method's conditions to match the system.
2. Group the instrument method into a method set with the processing method the test method or the laboratory's processing convention specifies.
3. Load the prepared solutions into autosampler vials, cap and label each vial, and place the vials in the sample carousels. Record each vial's identity and carousel position in the run record.
4. Build the sample set in the order the test method states: suitability injections first, then standards and samples, each drawn from its loaded vial. Confirm the vial positions in the sample set against the loaded carousels before starting.
5. Start the run and confirm the first injection begins and pressure and baseline behave as expected before leaving the system unattended.
6. Do not modify an instrument method, method set, or sample set while a run is in progress, except to stop the run.

### 5.5 Shutdown and storage

1. At the end of the run, flush salts from the system with water before any high-organic storage solvent, whenever a buffered mobile phase was used.
2. Store the column in the storage solvent its certificate states, capped, and record the storage solvent and date in the run record.
3. Leave the system in the state the next user expects: reservoirs labeled, waste within capacity, and the completed run record available for review.

### 5.6 Maintenance

1. Replace plunger seals, the seal wash assembly, and inlet check valve cartridges when priming or pressure behavior indicates wear, following the manufacturer's guide.
2. Preventive maintenance and calibration of the system are scheduled under SOP-QA-020.

## 6. Records

The run record for each analysis — sample set, instrument method identifier, column identity, and any interruption — is retained with the test record for the method performed, per SOP-QA-001.

## 7. References

- SOP-QA-001, Good Documentation Practices
- SOP-QA-002, Reporting Numerical Values
- SOP-QA-020, Calibration and Preventive Maintenance
- SOP-QC-003, Analytical Procedure Validation
- Waters Alliance e2695 Separations Module Operator's Guide, 715003794
- Empower 3 Getting Started Guide, 715005480

## 8. Revision history

- v1.0 (2026-12-04): Initial issue.
- v1.1 (2026-12-04): Vial loading made an explicit step of the run sequence, ahead of sample-set construction.
