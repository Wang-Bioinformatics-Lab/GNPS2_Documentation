# CMMC Dashboard

## Purpose

The CMMC Analysis Dashboard streamlines the exploration of microbial metabolite data. Starting from a finished GNPS2 FBMN or Everything Bagel job (or from your own MGF and feature table), it searches the library spectra against the CMMC microbial metabolite database directly in your browser, enriches the matches with the database metadata (what the *CMMC GNPS Network Enrichment* workflow does), and combines the result with the FBMN quantification table and sample metadata in a single interactive environment. Its modules range from statistical summaries to molecular network and taxonomic visualizations, providing researchers with actionable insights into the chemical diversity and microbial origins of their datasets.

## When to Use

Use the CMMC Analysis Dashboard after completing an FBMN or Everything Bagel workflow in GNPS2. It is most valuable when you want to:

* Combine CMMC enrichment results with quantitative FBMN data and metadata for integrated analysis.  
* Compare metabolite abundances between defined sample groups using box plots and statistical tests.  
* Identify unique or shared metabolites by source or origin with UpSet plots.  
* Explore structural relationships and potential novel compounds in molecular networks.  
* Map detected metabolites to microbial taxa, and search their spectra with MicrobeMASST.

This tool is particularly suited for post-processing and hypothesis generation in microbial metabolomics studies where linking chemistry to taxonomy is a priority.

## Accessing the App

The CMMC Analysis Dashboard is available at [https://cmmc-dashboard.gnps2.org/](https://cmmc-dashboard.gnps2.org/). Once opened, the page is divided into the **Inputs** panel at the top, where you choose the data source, load the example or enter a Task ID, and run the analysis, and the results below it, which appear after the analysis has run. Nothing you load leaves the browser, apart from the public lookups listed under **About the data**.

![](img/metaboapps/5_CMMC_dashboard/CMMC_dashboard_1.png)

**Figure 1:** CMMC Dashboard Inputs panel. (1) Data source tabs: **FBMN / Everything Bagel task**, **Own MGF + feature table** or **Existing CMMC enrichment task**. (2) Task ID and GNPS2 server. (3) **Load example** fills in the example dataset. (4) Optional sample metadata file. (5) **Library search settings and CMMC database files**: advanced settings of the search. (6) **Run analysis**. (7) **Clear cached database** removes the CMMC database stored in your browser.

## Input Requirements

To run the CMMC Analysis Dashboard, provide one of the following, using the tabs of the Inputs panel:

1. **FBMN / Everything Bagel task** \- The GNPS2 task identifier of a completed *Feature-Based Molecular Networking* or *Everything Bagel* workflow. The app reads the consensus spectra (`spectra_reformatted.mgf`), the feature table (`featuretable_reformated.csv`), the network (`network.graphml`) and the sample metadata (`merged_metadata.tsv`) from the job.
2. **Own MGF + feature table** \- Your own query MGF and feature table, for data that were not processed in GNPS2.
3. **Existing CMMC enrichment task** \- The task identifier of a completed *CMMC Enrichment* workflow, to explore its results without running the search again.

Optionally, upload a **Sample metadata** file (CSV, TSV) with a `filename` column, which replaces the metadata of the job.

* The sample names in this file **must exactly match** the sample identifiers in the FBMN quantification table.  
* Include descriptive metadata columns (e.g., sample type, treatment group) to enable grouping and filtering in visualizations. Columns whose names start with `ATTRIBUTE_` are listed first.

Workflows to generate the required **FBMN** or **Everything Bagel** task IDs can be run at [GNPS2.org](http://GNPS2.org). For more details on running these workflows, refer to the documentation: [FBMN Documentation](https://wang-bioinformatics-lab.github.io/GNPS2_Documentation/fbmn/) and [CMMC Enrichment Documentation](https://cmmc.gnps2.org/network_enrichment/).

## Output Overview

The CMMC Analysis Dashboard produces the following outputs:

* **Summary and annotation rate** \- Counts of CMMC matches, distinct structures, microbial taxa and samples, and a comparison of the annotation rate of the FBMN library search with the CMMC-KB search.
* **Box plots** \- Statistical box plots of the abundance of each matched feature across groups, with optional stratification and filtering by source or origin.
* **Enriched features** \- A searchable table of the CMMC matches, with a consistency check of the knowledge-base entries.
* **UpSet plot** \- Visualizes the intersections and unique occurrences of metabolites according to their source or origin, helping to identify shared and exclusive features.
* **Network** \- Shows relationships between metabolites based on MS/MS spectral similarity, enabling exploration of chemical families and potential novel compounds.
* **Taxonomy** \- The microbial taxa linked to the enriched features.
* **MicrobeMASST** \- Provides the USI of a feature to search its spectrum against a reference MS/MS database from bacterial and fungal monocultures, mapping it to its potential microbial origin.
* **Download & provenance** \- All result tables, and a provenance record of the analysis.

All outputs are interactive and can be filtered, customized, and downloaded.

## Step-by-Step Instructions

### Step 1 – Open the Application

Go to [https://cmmc-dashboard.gnps2.org/](https://cmmc-dashboard.gnps2.org/). The **Inputs** panel at the top is where you provide the data (see Figure 1).

### Step 2 – Enter the Task ID and Run the Analysis

In a real analysis scenario, choose the **FBMN / Everything Bagel task** tab, enter the Task ID of your job, select the **GNPS2 server** and, optionally, upload a sample metadata table.

**Tutorial Note:**  
For demonstration purposes, this guide uses the **built-in example dataset**. To load it, click **Load example** in the Inputs panel. This fills in the Task ID of the example job. Then click **Run analysis** to execute the pipeline. The first run downloads the job files and the CMMC database, which can take several minutes; the database is cached in your browser for the next runs.

![](img/metaboapps/5_CMMC_dashboard/CMMC_dashboard_2.png)

**Figure 2:** CMMC Analysis Dashboard Inputs panel with the example dataset loaded. (1) **Load example**: fills in the Task ID of the example job. (2) FBMN or Everything Bagel Task ID. (3) **Run analysis**: executes the pipeline using the provided inputs and settings.

### Step 3 – View the Results

#### Summary and Annotation Rate

When the analysis is complete, a message reports the number of matches found and whether the NPClassifier and taxonomy information was added. Below it, the summary shows the number of features with a CMMC match, the number of matches, the distinct structures, the microbial taxa, the matches whose knowledge-base entries conflict, and the number of features and samples in the data. The **Annotation rate** panel compares the share of features annotated by the FBMN library search with the share annotated by the CMMC-KB search, and how many features are annotated by both or by only one of them.

![](img/metaboapps/5_CMMC_dashboard/CMMC_dashboard_3.png)

**Figure 3:** Results overview. (1) Status message. (2) Summary counts. (3) Annotation rate: FBMN library search vs. CMMC-KB search.

#### Box Plots

The **Box plots** tab (see Figure 4) compares the abundance of each CMMC-matched feature between sample groups, in a stepwise workflow:

* **Step 1 – Primary grouping** (2): the metadata column used to group the samples (e.g., ATTRIBUTE_GF_SPF).  
* **Step 2 – Groups to compare** (3): the groups of that column to include in the plot.  
* **Step 3 – Statistical test** and significance level (4): the test is chosen automatically (Mann-Whitney U for two groups, Kruskal-Wallis for more), or can be set manually.  
* **Step 4 – Stratify by** (5, optional): a second metadata column, to compare the groups within each of its values (e.g., within each body part).  
* **Step 5 – Filter by source or origin** (6, optional): restricts the features to molecules of a given origin (e.g., de novo biosynthesis by microbes, microbial metabolism of host-derived molecules) or source (diet, drug, exposure, host, microbial).  
* **Step 6 – Feature to plot** (7): the feature to display; step through the features with the arrow buttons or the arrow keys.

The box plot (8) shows the peak area distribution for each group, with the statistical result above it and the pairwise comparisons below. The plot and its data can be downloaded as SVG, PNG, CSV or Python code, and **Copy link to this view** shares the current settings. The panel on the right (9) shows the details of the selected metabolite: name, structure, score, confidence, source and origin, with a link to the mirror plot and to more details. It also offers links to contribute information to the CMMC knowledge base or to request a correction.

![](img/metaboapps/5_CMMC_dashboard/CMMC_dashboard_4.png)

**Figure 4:** Box plots tab. (1) Tab selector. (2) Primary grouping. (3) Groups to compare. (4) Statistical test and significance level. (5) Stratify by. (6) Filter by molecule origin or source. (7) Feature to plot. (8) Box plot of the peak area per group. (9) Details of the selected metabolite, here amitriptyline.

#### Enriched Features

The **Enriched features** tab lists the CMMC matches (Figure 5). Use the filter (2) to search any field. The knowledge-base check (3) flags matches whose database entries disagree with each other, or are missing, by comparing the entries behind each matched spectrum by structure, confirmation and references; use the buttons to show *All*, *Conflicts*, *Needs a look* or *Low evidence* matches. Click a row of the table (4) to see the details of the match. The table shows, for example, the feature, the compound, the knowledge-base check, the score, the number of shared peaks, the source, the origin, the microbes and the NPClassifier classification.

![](img/metaboapps/5_CMMC_dashboard/CMMC_dashboard_5.png)

**Figure 5:** Enriched features tab. (1) Tab selector. (2) Filter. (3) Knowledge-base check and its filters. (4) Table of the CMMC matches.

#### UpSet Plot

The UpSet plot (see Figure 6) shows the intersections between sets of metabolites grouped either by **Source** or by **Origin** (selected with **Group metabolites by**, 2).

* Source categorizes metabolites based on their general provenance, such as microbial, host, diet, drug or exposure.  
* Origin groups metabolites by their biosynthetic or metabolic origin, e.g., de novo biosynthesis by microbes, microbial metabolism of host-derived molecules, or microbial metabolism of food molecules.

**Intersections shown** (3) sets how many combinations are displayed. In the plot (4), the vertical bars represent the size of the intersection (number of features) corresponding to the connected black dots in the matrix below.

* A single filled dot without connections represents a unique set (features belonging exclusively to that category).  
* Connected dots indicate features shared across multiple categories, with the intersection size displayed as the height of the corresponding bar.

![](img/metaboapps/5_CMMC_dashboard/CMMC_dashboard_6.png)

**Figure 6:** UpSet plot tab. (1) Tab selector. (2) Grouping by source or origin. (3) Number of intersections shown. (4) UpSet plot: bars indicate intersection sizes (number of features), and connected dots represent the categories included in each intersection.

This plot helps identify overlapping biological or dietary origins of detected metabolites, providing insights into potential shared metabolic pathways or cross-domain chemical signatures.

#### Network

The **Network** tab (see Figure 7) shows the molecular network neighbourhood of an annotated feature. Each node represents a feature, and edges indicate high spectral similarity (cosine score) between features.

* **Annotated feature** (2) \- Select the feature to show (singletons are excluded); the list gives the feature and the number of its network.  
* **Node label** (3) \- Label the nodes by **Feature ID** or **Precursor m/z**. **Show Δm/z on edges** displays the mass difference between connected nodes on the edges.  
* **Network graph** (4) \- Interactive visualization where the selected feature is red, features matched to the CMMC database are green, features with an FBMN library match are orange, and unannotated features are blue.

**Download SVG** saves the graph, and **Open the full network in the GNPS2 network browser** opens the complete network.

![](img/metaboapps/5_CMMC_dashboard/CMMC_dashboard_7.png)

**Figure 7:** Network tab. (1) Tab selector. (2) Annotated feature. (3) Node label and edge options. (4) Network graph, with the selected feature (amitriptyline, feature 19941) in red.

#### Taxonomy

The **Taxonomy** tab (Figure 8) shows the microbial taxa linked to the enriched features through the NCBI taxonomy IDs of the CMMC database. Select the taxonomic **Rank** (from superkingdom to strain) and the number of **Taxa shown** (2). The bars (3) give the number of enriched features linked to each taxon.

![](img/metaboapps/5_CMMC_dashboard/CMMC_dashboard_8.png)

**Figure 8:** Taxonomy tab. (1) Tab selector. (2) Taxonomic rank and number of taxa shown. (3) Number of enriched features linked to each taxon (here at genus level).

#### MicrobeMASST

MicrobeMASST enables users to link known or unknown MS/MS spectra to their potential microbiological producers. It leverages a curated database containing over 60,000 microbial monocultures (covering bacteria, fungi, and archaea) collected from diverse environments such as plants, soils, oceans, animals, and humans. By comparing the fragmentation pattern of a query spectrum to those in the GNPS/MassIVE repository, MicrobeMASST identifies matches and organizes them into an interactive **taxonomic tree**, making it easier to interpret the relationships between compounds and their microbial sources.

In the dashboard, the **MicrobeMASST** tab (Figure 9) prepares the search for you:

1. Select a **Feature** (2) from the list of matched features.  
2. Click **Copy USI** (3) to copy the Universal Spectrum Identifier of its spectrum (4).  
3. Click **Open MicrobeMASST** and paste the USI into the MicrobeMASST app to run the search.

![](img/metaboapps/5_CMMC_dashboard/CMMC_dashboard_9.png)

**Figure 9:** MicrobeMASST tab. (1) Tab selector. (2) Feature selector. (3) Copy the USI of the selected feature and open MicrobeMASST. (4) USI of the selected feature's spectrum.

#### Download & Provenance

The **Download & provenance** tab (Figure 10) lists the result files with their size and SHA-256 checksum: the enriched results, the taxonomy table, the raw library search hits and a provenance record. The enriched results and taxonomy have the same names and columns as the outputs of the CMMC enrichment workflow, so they can be used in other tools. The provenance record documents the inputs, settings, database versions and the checksum of every output file. **Download everything (.zip)** saves all of them at once.

![](img/metaboapps/5_CMMC_dashboard/CMMC_dashboard_10.png)

**Figure 10:** Download & provenance tab. (1) Tab selector. (2) Result files, with sizes and checksums. (3) Download everything as a .zip file.
