# Food Readout

## Purpose

The Food Readout app identifies and summarizes food-derived compounds detected in untargeted metabolomics datasets, enabling researchers to estimate dietary intake patterns directly from LC-MS/MS data. By matching experimental spectra against the GNPS Library and a curated Food metadata table, and organizing the results into structured food ontology categories, the app provides an interpretable overview of potential dietary exposures for downstream nutritional and biomedical analysis.

## When to Use

The Food Readout app is designed for untargeted metabolomics datasets acquired by LC-MS/MS, where the goal is to identify features matching known food-derived molecules. It can be applied in contexts such as nutrition and dietary intervention studies, microbiome-diet interaction research, food authenticity and safety monitoring, and broader exposome analyses. However, results should be interpreted with caution: the GNPS spectral library is not exhaustive, many metabolites are shared between food and non-food sources, and detection does not necessarily reflect recent consumption or absolute intake levels.

## Accessing the App

The Food Readout app can be accessed directly via its web interface at [https://foodreadouts.gnps2.org/](https://foodreadouts.gnps2.org/). No GNPS account is required for viewing results, but you will need the GNPS2 Task ID from a completed Everything Bagel job or library search job (or you can load the built-in example dataset). The interface is designed for straightforward use, with clearly labeled input fields and tooltips that provide additional guidance.

## Input Requirements

The app takes its food annotations from one of two sources, selected with the tabs of the **Inputs** panel:

* **Everything Bagel task** \- The GNPS2 Task ID of a completed Everything Bagel job. The app searches the job's features against a food reference library in your browser. Choose the **Reference library**: *Food library (500 foods)* or *Metabo Ontology (17 food groups)*. The reference library (about 27 MB) is downloaded from Zenodo on the first run and cached in your browser.
* **Library search + FBMN** \- The Task ID of a completed GNPS2 library search workflow against the GNPS food library, together with the Task ID of the FBMN workflow (or an uploaded sample feature table).

Both sources need:

* Biomarkers File \- the food ontology level used to group the biomarkers (for example level3, the default).
* Quantification Table \- peak area or intensity values for each detected feature across samples. With a Task ID, the app reads it from the job; otherwise upload a .csv or .tsv file. It should match the features in the Task ID’s results.  
* Metadata Table \- A .csv or .tsv file containing sample information (e.g., experimental groups, collection dates, dietary interventions). It must include a column named `filename` that matches the sample names in the quantification table exactly. **Run Analysis** stays disabled until a metadata file is provided.

These inputs allow the app to map detected food-related molecules to your dataset and generate dietary readouts in the context of your study design. The analysis runs in your browser, and uploaded files never leave your computer.

## Output Overview

The Food Readout app generates visual and tabular outputs that help interpret the occurrence and distribution of food-related metabolites in your untargeted LC–MS/MS dataset. These include:

* Sample Food Ontology \- a Sankey diagram showing how the food categories in your data are organized, from broad classes (level 1) to specific foods (level 3).  
* Box Plots of Food Biomarkers \- displays the abundance distribution of selected food biomarkers across samples or groups, making it easy to compare dietary signatures.  
* PCA Visualizations \- Principal Component Analysis plots showing clustering or separation of samples based on their food metabolite profiles.  
* Volcano Plot \- Highlights food biomarkers that differ significantly between groups, plotting fold change against statistical significance.  
* Downloadable Results \- All plots and processed tables can be exported for custom analysis or inclusion in reports.

These outputs provide a compact yet powerful view of dietary intake patterns inferred from metabolomics data.

## Step-by-Step Instructions

### Step 1 – Open the application

Navigate to the Food Readout app at [https://foodreadouts.gnps2.org](https://foodreadouts.gnps2.org). The **Inputs** panel has two tabs, one for each source of food annotations.

![](img/metaboapps/4_Food_Readout/Food_Readout_1.png)

**Figure 1:** Food Readout App interface, showing the **Everything Bagel task** tab of the Inputs panel. (1) Input source tabs: **Everything Bagel task** or **Library search + FBMN**. (2) **Try the NIST Vegan/Omnivore example** loads and analyzes a demonstration dataset. (3) Everything Bagel Task ID and reference library. (4) Biomarkers file and GNPS2 server. (5) **Run Analysis**, enabled once the inputs and the metadata file are provided. The metadata table is dropped on the area at the bottom right.

### Step 2 – Enter the Task ID and configure analysis parameters

In this tutorial, we will use the ***NIST Vegan/Omnivore dataset*** available directly within the app. Click **Try the NIST Vegan/Omnivore example** (2 in Figure 1). The app fills in the inputs and runs the analysis, so no further action is needed.

In a real analysis, you would instead:

* Choose the input source and enter your own Task ID (from an Everything Bagel job, or from a GNPS2 library search workflow and the matching FBMN workflow).  
* Select the reference library (Everything Bagel) and the biomarkers file.
* Upload a Metadata Table with sample information (it must contain a “filename” column matching your quantification table).
* Click **Run Analysis**. **Reset Session** clears all fields.

When the analysis finishes, the **Inputs** panel collapses to a one-line summary and a message reports the number of features matched, the food categories and the samples (Figure 2). Use **Edit inputs** to change the inputs and run again.

![](img/metaboapps/4_Food_Readout/Food_Readout_2.png)

**Figure 2:** Result of the example dataset. (1) Collapsed Inputs panel, showing the example and the biomarker level used. (2) Message summarizing the analysis: 67 features matched 11 food categories across 27 samples. Samples without a row in the metadata are reported and shown as NA.

### Step 3 – View the Results

#### Processed Food Metadata Table

The first output generated by the Food Readout App is the Processed Food Metadata Table. This table displays the estimated relative abundances for different food categories detected in the dataset, organized by sample (filename). Each column corresponds to a specific food category (e.g., dairy, egg, fungi), and the values (scaled from 0 to 100) represent the aggregated intensity of the characteristic metabolites of that category, calculated from mass spectrometry peak quantification. Click **Click to expand** to open the table; **Add Filter Field** and **Remove Filter Field** let you filter it.

![](img/metaboapps/4_Food_Readout/Food_Readout_3.png)

**Figure 3:** Processed Food Metadata Table generated by the Food Readout App. (1) Estimated relative abundances for the food categories (columns) across samples (rows). (2) **Download Processed Data** exports the table.

This output can be used to identify dietary patterns, compare food profiles between experimental groups, and perform further statistical analyses. The processed data can be downloaded for integration into external analysis workflows in R or Python.

#### Sample Food Ontology

The Sample Food Ontology is a Sankey diagram that shows how the food categories detected in your samples are organized in the food ontology, from level 1 (for example Animal, Fungi or Plant) through level 2 to level 3 (for example Dairy, Meat or Legume). Use the **Plot height** slider to resize it and **Download Sankey SVG** to save it.

![](img/metaboapps/4_Food_Readout/Food_Readout_7.png)

**Figure 4:** Sample Food Ontology. (1) Plot height slider. (2) Sankey diagram of the ontology levels 1 to 3 for the detected food categories. (3) Download as SVG.

#### Box Plot of Food Biomarkers

The Box Plot of Food Biomarkers visualization allows users to compare the relative abundances of selected food categories between groups.

* **(1)** Select categorical variable for x-axis: Choose the grouping variable from the metadata file (e.g., diet type).  
* **(2)** Select numerical variable for y-axis: Select one or more food categories from the processed metadata table to plot.  
* **(3)** Select the groups to compare: Define which groups within the chosen categorical variable should be contrasted (e.g., Omnivore vs. Vegan).  
* **(4)** Plot output: Displays box plots for each selected food category, with the result of the significance test (e.g., p < 0.05). The y-axis shows the relative intensity values, allowing visual identification of differences in dietary biomarkers between groups.

Choose the significance test (Kruskal-Wallis, Mann-Whitney U or t-test) and the plot style (log scale, hidden gridlines) next to the selectors. **Statistical Test Results** lists the test results in detail, and **Download Box Plot SVG** saves the figure.

![](img/metaboapps/4_Food_Readout/Food_Readout_4.png)

**Figure 5:** Box Plot of Food Biomarkers. (1) Select categorical variable for x-axis, (2) select numerical variable(s) for y-axis, (3) choose groups to compare, and (4) resulting box plot. The example shows the relative intensity of the “dairy” biomarkers in omnivore (red) and vegan (blue) samples, with the Kruskal-Wallis result indicating a statistically significant difference.

This plot is particularly useful for quickly identifying food categories that differ significantly between experimental or dietary groups, helping guide further statistical or biological interpretation.

#### PCA Visualization

The PCA Visualizations section provides an unsupervised multivariate analysis to explore patterns and separation between sample groups based on their food biomarker profiles. In the example shown below, principal component 1 (PC1) explains 75.67% of the variance and principal component 2 (PC2) explains 9.29%, with samples clearly clustering according to dietary classification (omnivore vs. vegan). This plot helps identify global differences in dietary intake patterns, while **Feature Names** lists the biomarkers used in the analysis.

![](img/metaboapps/4_Food_Readout/Food_Readout_5.png)

**Figure 6:** PCA Visualizations interface. (1) Select the number of PCA components, (2) choose the classifier column, (3) define the groups to compare, (4) PCA score plot showing sample clustering by diet type, with an ellipse of 2 standard deviations around each group, and (5) list of the features used.

#### Volcano Plot Visualization

The Volcano Plot visualization (Figure 7) combines statistical significance (p-value) and fold change to identify food biomarkers that differ between groups. The fold change is the log2 of the ratio of the group means (group 2 over group 1) of the readouts scaled from 0 to 100, and the p-values come from Student’s t-test, without multiple-testing correction. Points to the right represent biomarkers more abundant in vegans, and those to the left are more abundant in omnivores. The red horizontal dashed line marks the p-value threshold (default 0.05), while the blue vertical dashed lines indicate the fold change cutoff (default 0.5). This plot helps highlight the most discriminative biomarkers between dietary groups.

![](img/metaboapps/4_Food_Readout/Food_Readout_6.png)

**Figure 7:** Volcano Plot interface. (1) Group column and the two groups to compare, (2) p-value and fold change thresholds, (3) number of top labels and option to show labels, (4) volcano plot. Points in green indicate biomarkers higher in vegans, red indicates higher in omnivores, and gray indicates no significant difference.

## External Analysis and Support

Users can export food readout results in CSV or TSV format for further analysis. These files can be processed in R or Python to generate publication-ready visualizations, perform advanced statistical analyses, or integrate with other datasets. The Food Readout App is part of the GNPS downstream analysis ecosystem, *MetaboApps*. For questions, bug reports, or feature requests, users are encouraged to contact the app maintainers.

