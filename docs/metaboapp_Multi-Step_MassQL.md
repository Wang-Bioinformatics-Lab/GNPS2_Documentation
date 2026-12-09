# Multi-Step MassQL

## Purpose

The Multi-step MassQL app allows users to run sequential MassQL queries on the clustered MGF (consensus spectra) generated from GNPS2 Classical or Feature-Based Molecular Networking (CMN/FBMN) jobs. Everything Bagel jobs are also supported. By sequentially using multiple query conditions, users can refine candidate detection (e.g., first filtering for a general fragment, then narrowing to specific isomers), making it especially useful for exploring structurally related features such as bile acid isomers.

## When to Use

While it will be further expanded to other metabolite classes, currently, please use this app exclusively when working with datasets in which bile acids and their isomers are expected or of interest. It is particularly valuable for:

* Detection of bile acids within untargeted metabolomics datasets.  
* Confident annotation of structural and stereo isomers through a validated multi-step MassQL query sequence tuned to the characteristic MS/MS fragmentation signatures of bile acids.  
* Enhancing reproducibility in bile acid annotation by applying the same standardized detection logic across multiple datasets.

* Expanding the annotated chemical space of bile acids by assigning stereo and regioisomers for the steroid cores by only using MS/MS spectra.

## Accessing the App

* URL: [https://multistep-massql.gnps2.org/](https://multistep-massql.gnps2.org/)  
* Also accessible from the **Downstream Analysis** section of FBMN job pages in GNPS2.

## Input Requirements

* GNPS2 Task ID from a completed, public CMN, FBMN or Everything Bagel job  
* Or click “**Load example**” to run the pipeline on a demonstration dataset.

## Step-by-Step Instructions

The figures below use the app's **Load example** dataset. The MassQL search runs entirely in your browser; your data are not sent anywhere.

### Step 1 – Open the Application

Open the app in your browser using the direct URL: [https://multistep-massql.gnps2.org/](https://multistep-massql.gnps2.org/)

At the top of the page, **Bile-acid ontology trees** shows the mono-, di- and trihydroxy classification trees that the queries follow. Below it, **1 · Data source** is where you load your data.

![](img/metaboapps/2_Multi_step_MassQL/Multi_step_MassQL_1.png)

**Figure 1:** Initial interface of the Multi-step MassQL bile-acid isomer annotation app. (1) GNPS2 Task ID and server. (2) **Load example** loads a demonstration dataset. (3) **Run bile-acid pipeline** applies the validated sequence of MassQL queries. No query editing is needed.

### Step 2 – Load the Data

Paste your Task ID into **GNPS2 Task ID** (1 in Figure 1), choose the **Server** and click **Fetch task**. This retrieves the clustered MGF associated with your molecular networking job. Everything Bagel jobs are also supported: for them, the app uses the MGF of aligned features of the job. Make sure the job is public; otherwise the app will not be able to access the data. Alternatively, click **Load example** (2) to test the app, or drop your own `.mgf` file (optionally with a library-matches `.tsv`) on the drop area.

### Step 3 – Run the Analysis

Click **Run bile-acid pipeline** (3 in Figure 1). The pre-configured bile acid MassQL queries are applied to the consensus MGF. When the analysis finishes, the app reports how many scans passed stage-1 filtering and were classified.

### Step 4 – View the Results

The results are shown in five tabs: **Visualizations**, **Classified**, **Library Matches**, **Full Table** and **Executed Queries**. The counters at the top of each tab give the total number of scans, how many passed stage-1 filtering, how many were classified and how many are potentially chimeric.

![](img/metaboapps/2_Multi_step_MassQL/Multi_step_MassQL_2.png)

**Figure 2:** Result tabs of the Multi-step MassQL app: (1) Visualizations, Classified, Library Matches, Full Table and Executed Queries.

#### Visualizations Tab

The **Visualizations** tab (Figure 3) shows the **bile acid classification tree** for each classified feature. Select a feature from the list, or step through the features with the arrow buttons; the classification path of the selected feature is highlighted in the tree and written above it. A feature that satisfies more than one isomer query, which can happen for a chimeric spectrum, is flagged and has all of its classifications listed. Use **Download tree (SVG)** to save the figure. Clicking a node of the tree filters the Classified tab to the features whose path passes through that node.

![](img/metaboapps/2_Multi_step_MassQL/Multi_step_MassQL_3.png)

**Figure 3:** Visualizations tab. (1) Summary counters. (2) Feature selector with previous/next buttons. (3) Classification of the selected feature, here *Trihydroxy* → *Trihydroxy_stage1*. (4) Classification tree. Each column is a classification level: category (green), stage 1 and stage 2 confirmation (teal and blue), then isomer levels 1 to 3 (purple shades). The path of the selected feature is highlighted and the other nodes are faded.

#### Classified Tab

The **Classified** tab (Figure 4) lists every classified feature with its **most specific class** and its **full path** through the tree, and the query validation results. It is useful for checking the evidence behind each annotation and for exporting the classification. Use the filters to narrow the table: *most specific class*, *tree node*, *full path*, *query validation*, *scan*, *precursor m/z* and *chimeric*, and **Clear filters** to reset them. Scroll the table sideways to see more columns, such as the precursor mass and the compound name.

![](img/metaboapps/2_Multi_step_MassQL/Multi_step_MassQL_4.png)

**Figure 4:** Classified tab. (1) Tab selector. (2) Summary counters. (3) Filters. (4) **Download TSV** and **MGF (validated)** buttons. (5) Table with one row per classified feature (scan).

#### Library Matches Tab

The **Library Matches** tab lists the consensus spectra that matched a GNPS reference library, together with their classification and query validation (Figure 5). This view shows which library-annotated compounds were also classified by the MassQL queries. If the library annotation of the steroid core and the MassQL isomer prediction disagree, validate the result with further experiments, such as retention time matching with authentic standards. Such a validation is needed to confirm all predicted steroid core assignments.

![](img/metaboapps/2_Multi_step_MassQL/Multi_step_MassQL_5.png)

**Figure 5:** Library Matches tab. (1) Tab selector. (2) Summary counters. (3) Table filter (here “_stage1;”, which keeps the validated rows) and **Download TSV**. (4) Table of matched spectra with scan, classification, query validation and compound name.

#### Full Table Tab

The **Full Table** tab contains all consensus spectra of the job, whether or not they matched a library entry, so you can evaluate the query matches across annotated and unannotated features (Figure 6). As in the other tabs, the table can be filtered, sorted and downloaded.

![](img/metaboapps/2_Multi_step_MassQL/Multi_step_MassQL_6.png)

**Figure 6:** Full Table tab. (1) Tab selector. (2) Summary counters. (3) Table filter (here “hydroxy”) and download buttons. (4) Table of all consensus spectra with scan, query validation and precursor *m/z*.

The **Executed Queries** tab records the sequence of MassQL queries that was run, for documentation and reproducibility.
