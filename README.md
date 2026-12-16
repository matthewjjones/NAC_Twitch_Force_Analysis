# NAC_Twitch_Force_Analysis
MATLAB analysis pipeline for isometric muscle twitch force signal processing and contractile kinetics.
# Isometric Muscle Twitch Force Analysis (`NAC_Absolute_Force_Analysis.m`)

This repository contains the custom MATLAB script used to process and analyze isometric twitch force recordings from extensor digitorum longus (EDL) and soleus muscles in Young and Old cohorts before and after N-acetylcysteine (NAC) treatment.

## Overview

The analysis pipeline performs the following signal processing and contractile kinetic calculations:
1. **Signal Smoothing:** Applies a third-order Savitzky-Golay filter (101-sample frame length; 10.1 ms window at 10 kHz) to raw force recordings.
2. **Baseline Subtraction:** Computes passive baseline tension during the pre-stimulation window (`0` to `0.2500 s`) and subtracts it from the smoothed force trace to isolate active twitch force.
3. **Absolute Force Kinetics:** Extracts peak force, active force, time-to-peak force, maximum contraction rate ($+dF/dt_{\max}$), maximum relaxation rate ($-dF/dt_{\min}$), and half-relaxation time ($\text{RT}_{50}$) using central finite differences (`gradient`).
4. **Normalized Force Kinetics:** Normalizes individual baseline-subtracted traces from `0%` (baseline) to `100%` (peak active force) to calculate force-independent contraction and relaxation rates ($\%\cdot\text{ms}^{-1}$), normalized $\text{RT}_{50}$ ($\text{ms}$), and half-relaxation rate ($50\% / \text{RT}_{50}$).
5. **Data Export:** Compiles subject-level metrics for `preNAC` and `postNAC` conditions into separate worksheets in a single Excel output file.

## Requirements

* **MATLAB R2025a** (MathWorks, Natick, MA)
* **Signal Processing Toolbox** (required for `sgolayfilt`)

## Expected Input Format

The script reads an Excel workbook (`.xlsx`) containing two worksheets:
* `preNAC Absolute Force`
* `postNAC Absolute Force`

### Worksheet Layout
* **Rows:** Sequential time-series force samples recorded at **10 kHz** ($\Delta t = 0.1\text{ ms}$), with electrical stimulation occurring at approximately `0.2501 s`.
* **Columns:** Individual subject force traces ordered sequentially by group (Columns 1–10: `Young`; Columns 11–20: `Old`). Any columns containing `"Average"` in the header are automatically excluded.

## Usage

1. Clone or download this repository.
2. Open `NAC_Absolute_Force_Analysis.m` in MATLAB.
3. Update the **User Configuration** block at the top of the script:
   ```matlab
   muscleName = 'EDL';                   % Set to 'EDL' or 'Soleus'
   inputFile  = 'YOUR_INPUT_FILE.xlsx';  % Path to your input Excel workbook
   ```
4. Run the script. Subject-level results are printed to the MATLAB Command Window and exported to `[muscleName]_AbsoluteForce_Twitch_Analysis.xlsx` with two sheets (`PreNAC_Results` and `PostNAC_Results`).

## Output Variables

| Column Name | Description | Units |
| :--- | :--- | :--- |
| `Subject` | Subject identifier from input column header | Text |
| `Group` | Cohort assignment (`Young` or `Old`) | Text |
| `Baseline_Force` | Mean passive tension from `0` to `0.2500 s` | Force unit |
| `Peak_Force` | Maximum smoothed force reached during twitch | Force unit |
| `Active_Force` | Peak force minus baseline force | Force unit |
| `Max_Contraction_Rate_raw` | Peak positive derivative ($+dF/dt_{\max}$) | Force unit / s |
| `Max_Relaxation_Rate_raw` | Peak negative derivative ($-dF/dt_{\min}$) | Force unit / s |
| `Normalized_Contraction_Rate_raw` | $+dF/dt_{\max}$ divided by active force | $\text{s}^{-1}$ |
| `Normalized_Relaxation_Rate_raw` | $|{-dF/dt_{\min}}|$ divided by active force | $\text{s}^{-1}$ |
| `Time_to_Peak_s` | Timestamp of peak force from recording start | s |
| `Time_to_Max_Contraction_s` | Timestamp of peak contraction rate | s |
| `Time_to_Max_Relaxation_s` | Timestamp of peak relaxation rate | s |
| `Half_Relaxation_Time_s` | Time from peak force to 50% active force decay | s |
| `Max_Contraction_Rate_percent_per_ms` | Peak contraction rate from 0–100% normalized trace | $\%\cdot\text{ms}^{-1}$ |
| `Max_Relaxation_Rate_percent_per_ms` | Absolute peak relaxation rate from normalized trace | $\%\cdot\text{ms}^{-1}$ |
| `Half_Relaxation_Time_normalized_ms` | Half-relaxation time ($\text{RT}_{50}$) from normalized trace | ms |
| `Half_Relaxation_Rate_percent_per_ms` | Half-relaxation rate ($50\% / \text{RT}_{50}$) | $\%\cdot\text{ms}^{-1}$ |

## Citation

If you use this code in your research, please cite the archived repository:

> Matthew J. Jones. (2026). NAC_Twitch_Force_Analysis(Version 1.0.0) MATLAB R2025a. Zenodo. DOI: 10.5281/zenodo.25307460
