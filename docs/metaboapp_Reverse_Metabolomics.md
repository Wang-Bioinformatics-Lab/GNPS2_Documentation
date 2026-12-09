# Reverse Metabolomics

## Purpose

The **Reverse Metabolomics** application applies a discovery-driven strategy to systematically mine large-scale public LC-MS/MS metabolomics repositories. Starting from one or more MS/MS spectra of interest, it enables the identification of potential molecular producers, organ or biofluid distributions, and other biologically relevant associations by integrating spectral matches with curated dataset metadata. By leveraging millions of deposited LC–MS/MS runs and billions of spectra from repositories such as MetaboLights, Metabolomics Workbench, and GNPS/MassIVE, this approach transforms untargeted metabolomics into a big data framework for hypothesis generation and biological insight.

## When to Use

The Reverse Metabolomics application is most appropriate when starting from one or more annotated or unannotated MS/MS spectra to investigate their distribution and context across large-scale public metabolomics datasets. It is particularly useful for determining whether a molecule of interest is associated with specific organisms (including microorganisms, plants, or animals), tissues, biofluids, disease states, dietary influences, or other experimental conditions. This approach enables linking molecular features to potential biological functions, sources, or origins by leveraging repository-scale data and associated metadata.

## Accessing the App

The Reverse Metabolomics application can be accessed via the GNPS2 platform at [https://reverse-metabolomics.gnps2.org/](https://reverse-metabolomics.gnps2.org/). Upon opening, users are presented with an interface to input one or multiple Universal Spectrum Identifiers (USIs) representing the MS/MS spectra of interest. Example USIs are available, allowing users to explore the workflow without preparing their own inputs in advance.

## Input Requirements

The Reverse Metabolomics Analysis Tool requires Universal Spectrum Identifiers (USIs) as its primary input. A USI is a standardized identifier that uniquely points to an individual MS/MS spectrum of a small molecule within a public repository. USIs are widely used in the GNPS/MassIVE ecosystem and can also be obtained from repositories such as the Proteomics Identifications Database, MassBank, MetaboLights, Metabolomics Workbench, or Zenodo, as well as from in-house datasets. USIs can also be obtained for jobs run within the GNPS2 ecosystem (such as molecular networking jobs). In this workflow, USIs serve as the key search terms for MASST queries, enabling the retrieval of datasets, files, and scan numbers that match the specified parameters.

## Output Overview

After running the search, the Reverse Metabolomics Analysis Tool provides multiple outputs to facilitate interpretation and downstream analysis. The searches are run with FASST (fast MASST) against the public repository index, and the matches are joined to the ReDU sample metadata. The results are shown as interactive heatmaps that summarize the distribution of the matching MS/MS spectra across sample groups defined by the associated metadata (a query with a single compound gets a bar chart instead of a heatmap). The heatmap updates as you change the filters and options.

Results can be downloaded as CSV tables or SVG images for external analysis and reporting. Three heatmap types are available:

* Raw counts – Displays the absolute number of direct spectral matches per metadata category.  
* Log-transformed counts – Applies a log₂ transformation to highlight patterns in low-abundance matches.  
* ReDU-normalized counts – Adjusts spectral match counts according to the relative availability of samples in the ReDU database, enabling a fairer comparison between categories.

## Step-by-Step Instructions

### Step 1 – Open the application

Access the Reverse Metabolomics webpage by navigating to [https://reverse-metabolomics.gnps2.org/](https://reverse-metabolomics.gnps2.org/). The analysis runs in your browser: your ReDU file never leaves your machine, and only the USIs and search settings are sent to the FASST search service. The page has two steps:

1. **ReDU sample metadata** – the metadata used to interpret the matches. A copy of the ReDU metadata is built into the page, and the card shows the number of files it describes and its version. ReDU is updated daily; to use newer data, download the dump from [redu.gnps2.org/dump](https://redu.gnps2.org/dump) and load it with **Load a newer file**. It is saved in your browser for next time (**Export compact copy** and **Forget saved copy** manage the saved copy).  
2. **Search configuration** – the query spectra and the search parameters, as described below.

The **Search configuration** step has the following options:

1. **Example set 1**, **Example set 2** and the **Paste or import a list…**, **Export list**, **+ Add row** and **Clear** buttons – fill in or manage the list of query spectra.  
2. **Query spectra (USIs)** – a table where users can manually enter or paste USIs along with the corresponding compound names. There is no limit on the number of USIs.  
3. **FASST search parameters** – adjustable search settings.  
4. **Run FASST search** – starts the search across public LC–MS/MS datasets.  
5. **New query** – clears the query and the results to start again. **Copy shareable link** copies a link that keeps your query and settings.

![](img/metaboapps/7_Reverse_Metabolomics/Reverse_Metabolomics_1.png)

**Figure 1.** Initial interface of the *Reverse Metabolomics Analysis Tool*. (1) ReDU sample metadata. (2) Example sets and tools to import or export a list of USIs. (3) Table of query spectra (USIs and compound names). (4) FASST search parameters. (5) Button to run the search (*Run FASST search*). (6) Button to start a new query.

The FASST search parameters (Figure 2) are: (1) the database (the FASST index to search), (2) analog search on or off, (3) the precursor *m/z* tolerance, which is also used to filter the matches by delta mass, (4) the fragment *m/z* tolerance, and (5) the minimum cosine similarity threshold.

![](img/metaboapps/7_Reverse_Metabolomics/Reverse_Metabolomics_2.png)

**Figure 2:** FASST search parameters, showing (1) the database for spectral matching, (2) the option to enable or disable analog search, (3) precursor *m/z* tolerance, (4) fragment *m/z* tolerance, and (5) cosine similarity threshold for match acceptance.

### Step 2 – Enter the USI and configure analysis parameters

In this step, Universal Spectrum Identifiers (USIs) are entered into the table, each corresponding to a specific MS/MS spectrum of interest (Figure 3). For demonstration purposes, the built-in example is used: **Example set 1** fills the table with predefined USIs and compound names — *phenylalanine–cholic acid* (Phe–CA), *phenylalanine–butanoic acid* (Phe–C4:0), and *histidine–butanoic acid* (His–C4:0). The precursor *m/z* tolerance can then be set to define the allowed mass deviation, after which the analysis is started by clicking **Run FASST search**.

![](img/metaboapps/7_Reverse_Metabolomics/Reverse_Metabolomics_3.png)

**Figure 3:** Data input interface of the Reverse Metabolomics App, showing (1) the example sets, (2) the USI and compound name table with the molecules Phe–CA, Phe–C4:0, and His–C4:0, (3) the precursor *m/z* tolerance, and (4) the button to run the search.

### Step 3 – View the Results

The searches are run for each USI, with a progress bar and a message for each of them. When they finish, the app reports the number of matches and the **Analysis options** and the heatmap are shown (Figure 4). The **Organism** filter (1) restricts the results to Humans, Rodents or All organisms (or to a manual list of taxa). The **Analysis variable** (2) is the ReDU metadata variable used to group the matches – body part, disease, biological sex or age – and **Exclude from analysis** (3) optionally removes specific categories from the analysis. Heatmap settings include the **Heatmap type** (4) – raw counts, log-transformed counts, or ReDU-normalized counts – and the **Clustering metric** (5), with options such as *Bray-Curtis*, *Canberra*, *Correlation*, *Cosine*, *Euclidean*, among others. The columns and rows can also be clustered (6), and the size of the heatmap adjusted.

![](img/metaboapps/7_Reverse_Metabolomics/Reverse_Metabolomics_4.png)

**Figure 4:** Analysis options and heatmap settings: (1) organism filter (Humans, Rodents, All organisms), (2) analysis variable, (3) optional exclusion of categories, (4) heatmap type (raw, log-transformed, ReDU-normalized), (5) clustering metric (e.g., *Bray-Curtis, Canberra, Correlation, Cosine, Euclidean*), and (6) clustering of columns and rows.

The heatmap reveals patterns of spectral matches across the selected analysis variable. For example, using the provided dataset, Figure 5 shows the heatmaps generated for (1) **Body part**, highlighting the distribution of the compounds *His-C4:0*, *Phe-C4:0*, and *Phe-CA* across different body parts, and (2) **Disease**, illustrating their occurrence across various disease states. These visualizations facilitate the identification of biological or clinical contexts where specific compounds are more prevalent. **Download data (CSV)** exports the data behind the heatmap and **Download chart (SVG)** saves the figure.

![](img/metaboapps/7_Reverse_Metabolomics/Reverse_Metabolomics_5.png)

**Figure 5:** Example heatmaps generated from the example dataset: (1) spectral matches by body part and (2) spectral matches by disease.

Below the heatmap, the results are also given as tables and charts:

* **Counts by body part** (or by the chosen variable) – the number of matches per category, with the compounds and the dataset accessions behind them (Figure 6). **Download counts table** exports it.  
* **Datasets distribution** – the number of spectral matches per dataset (Figure 7). Select the compound, stratify by a category, and choose how many datasets to show.  
* **Merged dataset** – the table with all matched spectra and their associated metadata (Figure 8). It includes information such as delta mass, USI, charge, cosine score, number of matching peaks, dataset, status and the query scan, and allows detailed inspection of the search results. Click a column header to sort, and click **View** to open the mirror plot of the query against the match. The complete table can be downloaded with **Download full merged dataset** for offline analysis and integration into other workflows.

![](img/metaboapps/7_Reverse_Metabolomics/Reverse_Metabolomics_7.png)

**Figure 6:** Counts by body part. (1) Table with the number of matches per category, and the compounds and datasets involved. (2) Button to download the counts table.

![](img/metaboapps/7_Reverse_Metabolomics/Reverse_Metabolomics_8.png)

**Figure 7:** Datasets distribution. (1) Selectors for the compound, the category to stratify by and the number of datasets shown. (2) Bar chart of the spectral matches per dataset.

![](img/metaboapps/7_Reverse_Metabolomics/Reverse_Metabolomics_6.png)

**Figure 8:** Data preview and export options. (1) Preview of the merged dataset with spectral match details and metadata. (2) Button to download the full merged dataset.

## Citations

Charron-Lamoureux, V., Mannochio-Russo, H., Lamichhane, S. *et al.* A guide to reverse metabolomics—a framework for big data discovery strategy. *Nature Protocols* (2025). [https://doi.org/10.1038/s41596-024-01136-2](https://doi.org/10.1038/s41596-024-01136-2)

Wang, M., Jarmusch, A.K., Vargas, F. et al. Mass spectrometry searches using MASST. *Nature Biotechnology* (2020). [https://doi.org/10.1038/s41587-019-0375-9](https://doi.org/10.1038/s41587-019-0375-9)