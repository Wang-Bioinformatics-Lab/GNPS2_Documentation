# Drug Readout

## Purpose

The Drug Readout App streamlines the detection and annotation of drugs and their metabolites in untargeted LC-MS/MS datasets by leveraging the curated GNPS Drug Library. This resource contains reference spectra for both parent drugs and structurally related metabolites/analogs, enriched with structured metadata including exposure source, therapeutic class, pharmacologic class, therapeutic indication, and mechanism of action. By integrating chemical annotation with rich metadata, the app enables researchers to rapidly generate interpretable drug exposure profiles from untargeted metabolomics experiments facilitating downstream analysis.

## When to Use

Use the Drug Readout App to identify and interpret drug exposures directly from untargeted metabolomics data. The drug readout is especially valuable if information on medication use is unavailable or incomplete, or for stratifying cohorts based on specific drug classes (e.g., antibiotics, antifungals), detecting unreported exposures (e.g. over-the-counter and recreational drugs, non-adherence) or environmental exposures, and retrospectively assessing pharmacologic influences on metabolic or microbiome profiles.

## Accessing the App

* URL: [https://drugreadouts.gnps2.org/](https://drugreadouts.gnps2.org/) 

* Also accessible from the **Downstream Analysis** section of FBMN job pages in GNPS2.

## Input Requirements

* GNPS2 Task ID for a completed FBMN or Everything Bagel job (for FBMN, we recommend using the GNPS Drug Library mgf to increase the coverage of your drug detection, especially for drug metabolites. Spectral library can be downloaded from https://zenodo.org/records/15259192). Alternatively, the app accepts your own files without a Task ID: the FBMN result tables, or a feature table together with a query MGF.

* Peak Area Threshold – only detections with peak area above this value will be considered

* Blank IDs (optional) – substrings to identify blank or control columns, separated by a pipe (“|”) character. If provided, these columns will be removed from the analysis. Otherwise, all columns will be included.

## Step-by-Step Instructions

### Step 0 – Download the GNPS Drug Library mgf and run the FBMN job

Download the two mgf files from [https://zenodo.org/records/15259192](https://zenodo.org/records/15259192). Specifically, “GNPS_Drug_Library_Spectra_Drugs_and_Metabolites.mgf” contains reference spectra for drugs and known drug metabolites collected from the GNPS Spectral Library and MSnLib. “GNPS_Drug_Library_Spectra_Drug_Analogs.mgf” contains MS/MS spectra of propagated drug analogs, which were developed by spectral alignment against ~3,500 publicly accessible untargeted metabolomics datasets. We recommend including both mgf files in the FBMN job. Users will have the option to include or exclude analog matches in the Drug Readout App.

Upload the mgf files to your personal GNPS2 account. Then use these two mgf files as the Input Spectral library for your FBMN job (Figure 1).

![](img/metaboapps/3_Drug_Readout/Drug_Readout_1.png)

**Figure 1:** Example of selecting the GNPS Drug Library as input in the Feature-Based Molecular Networking workflow. (1) In the File Selection – Input Spectral Library Folder section, choose the desired library folder and click “Add Selected File to Input Spectral Library Folder.” (2) Confirm that the selected files appear in the File Selection – Input Spectral Library Folder list.

### Step 1 – Open the application

Navigate to the Drug Readout App URL: [https://drugreadouts.gnps2.org/](https://drugreadouts.gnps2.org/)

The analysis runs in your browser. Task and reference files are fetched directly from GNPS2 and Zenodo, and uploaded files stay on your computer.

![](img/metaboapps/3_Drug_Readout/Drug_Readout_2.png)

**Figure 2:** Landing page of the Drug Readout App. The **Inputs** panel has three tabs: **GNPS2 task**, **FBMN tables** and **Feature table + query MGF**.

### Step 2 – Enter the Task ID and configure analysis parameters

In the **GNPS2 task** tab, users can either click **Load example** to use the dataset provided in the app, or enter their own GNPS2 Task ID and choose the **GNPS2 server**. The app identifies the workflow of the job (FBMN or Everything Bagel) from its GNPS2 metadata. To use your own files instead, switch to the **FBMN tables** tab or the **Feature table + query MGF** tab. **About the input files** describes the files each tab expects.

The *Peak area threshold* defines the minimum peak area required for a detection to be considered (default: 1000). Optionally, users can specify one or more substrings in the *Blank IDs* field (separated by “|”) to identify and exclude blank or control samples from the analysis (e.g., entering “QC” will remove all columns with “QC” in their name). If no blank IDs are provided, all columns will be included in the analysis.

![](img/metaboapps/3_Drug_Readout/Drug_Readout_3.png)

**Figure 3:** Input panel of the *Drug Readout Analysis* app with the example loaded. (1) **Load example** – loads a preconfigured dataset for demonstration; (2) **Task ID** – field to enter the GNPS2 Task ID; (3) **Peak area threshold** – minimum peak area for detections to be included in the analysis (default: 1000); (4) **Blank IDs** – substrings to identify blank or control sample columns; (5) **Run analysis** – starts the analysis with the provided parameters; (6) **Clear session** – resets all fields and clears the session to start a new analysis from scratch. **Fetch latest metadata** fetches the current drug metadata.

Click **Run analysis**. When it finishes, the app reports the number of drug-associated annotations and samples, the inputs panel collapses, and the results appear below.

### Step 3 – View the Results

#### Drug Detection Summary

The first panels summarize the detection of drugs across all samples. **Drug detection summary** (1) reports the total number of samples, the number of drug categories detected (based on FDA pharmacologic classification), the number and percentage of samples with any drug, and the number of annotated features. **Specific drug categories** (2) lists the number and percentage of samples containing drugs of predefined therapeutic groups (e.g., antibiotics, antidepressants, antihypertensives, statins, among others). These metrics allow rapid assessment of overall drug exposure in the dataset.

![](img/metaboapps/3_Drug_Readout/Drug_Readout_4.png)

**Figure 4:** Drug detection summary. **(1)** Drug detection summary: total samples, drug categories, samples with any drug and annotated features. **(2)** Specific drug categories: number and percentage of samples containing drugs from selected therapeutic classes.

#### Top Pharmacological Classes

The **Top pharmacological classes** panel displays the most frequently detected drug classes in the dataset. **Classes to display** (1) defines how many classes are shown in the plot. The **Drug analogs** option (2) lets you include or exclude drug analog matches from the analysis. The bars (3) show the number and percentage of samples with at least one drug of each class. The underlying data can be exported with **Download TSV** (4).

![](img/metaboapps/3_Drug_Readout/Drug_Readout_5.png)

**Figure 5:** Top pharmacological classes. (1) Number of classes to display. (2) Drug analogs filter to include or exclude analog matches. (3) Bar plot of the top pharmacological classes, ranked by the number of samples that contain at least one drug of each class. (4) Download of the table underlying the plot.

The rest of the results are organized in four tabs: **Feature annotations**, **Drug detection**, **Class summary** and **Classification overview**.

#### Feature Annotations Tab

The **Feature annotations** tab lists all detected features that match entries in the reference drug databases. Each row corresponds to a feature, and the columns include:

* Feature ID and Spectrum ID – identifiers for tracking the feature in GNPS2 and related workflows.

* Compound Name – the matched drug or analogs, sometimes including delta mass values when the match is to a derivative.

* Cosine Score – a measure of spectral similarity between the detected feature and the reference spectrum (values closer to 1.0 indicate higher confidence).

* Matched Peaks – the number of fragment ions that matched between the feature and the reference spectrum (higher counts generally mean more reliable matches). Annotations shaded as *low confidence* indicate matches (cosine score \< 0.9 or ≤ 2 matched peaks) and should be interpreted with caution.

* Name\_parent\_compound \- useful for drug metabolites to identify the parent drug.

* Chemical source \- exposure sources of the chemical (as a combination of endogenous, food, medical, personal care, industrial). Useful to exclude chemicals with medical use that could also come from endogenous or food sources.

* Pharmacologic class, therapeutic area, therapeutic indication: pharmacologic information about the drug, useful for downstream analysis.

Features excluded by default are listed under **Features excluded by default**.

You can use the **Filter annotations** field (1) to search any field of the table, for example specific compounds, drug classes or scores. You can also edit the blue classification cells. After editing, click **Apply edits & recalculate** (2) and all the results will be updated. **Remove low-confidence & rerun** (3) removes all low-confidence annotations in one step and recalculates. **Download TSV** (4) exports the table.

![](img/metaboapps/3_Drug_Readout/Drug_Readout_6.png)

**Figure 6:** Feature annotations tab. (1) Filter field. (2) Apply edits & recalculate. (3) Remove low-confidence annotations & rerun. (4) Download TSV. (5) Table of matched drug annotations with associated metadata.

#### Drug Detection Tab

The **Drug detection** tab reports, for each sample, whether a drug of each pharmacological class was detected (*Yes* or *No*, with detections highlighted). Use **Show results** (2) to choose between excluding or including drug analogs, and **Download TSV** (3) to export the table.

![](img/metaboapps/3_Drug_Readout/Drug_Readout_7.png)

**Figure 7:** Drug detection tab. (1) Tab selector. (2) Choice between results excluding or including drug analogs. (3) Download TSV. (4) Detection table with one row per sample and one column per drug class.

#### Class Summary Tab

The **Class summary** tab provides an overview of how drug classes co-occur across the analyzed samples. The UpSet plot (4) shows the unique combinations of drug classes: each top bar is the number of samples containing exactly that combination, the left bars count the samples containing each class, and the connected dots identify the classes in each combination. You can adjust the number of top classes displayed and the maximum number of samples considered, and include or exclude drug analogs (2). Use the download buttons (3) to save the plot as SVG or the table as TSV. This view helps identify common co-occurrence patterns that may be biologically or clinically relevant.

![](img/metaboapps/3_Drug_Readout/Drug_Readout_8.png)

**Figure 8:** Class summary tab. (1) Tab selector. (2) Controls for the number of top classes, the maximum number of samples and the inclusion of analogs. (3) Download plot (SVG) and table (TSV). (4) UpSet plot showing the combinations of drug classes across samples.

#### Classification Overview Tab

The **Classification overview** tab shows a Sankey diagram that links therapeutic areas, pharmacological classes and parent compounds. The width of the flows is proportional to the number of detections across samples. Users can control how many therapeutic areas and pharmacological classes are displayed, whether drug analogs are included or excluded (2), and download the diagram as SVG (3).

![](img/metaboapps/3_Drug_Readout/Drug_Readout_9.png)

**Figure 9:** Classification overview tab. (1) Tab selector. (2) Controls for the number of therapeutic areas and pharmacological classes, and for the analogs. (3) Download SVG. (4) Sankey diagram linking therapeutic areas, pharmacological classes and parent compounds.
