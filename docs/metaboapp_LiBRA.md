# LiBRA - Library-Based Ranking of Annotations

<p align="center">
  <img src="../img/metaboapps/8_LiBRA/LiBRA_logo.png" alt="LiBRA logo" width="420" class="off-glb">
</p>

## Purpose

LiBRA picks one library annotation per feature from an Everything Bagel job. Instead of simply keeping the highest cosine score, it ranks hits by how well the structures in each spectral library have been verified (evidence tiers), or by a set of libraries that you choose. It can also check bile acid, carnitine and polyethylene glycol (PEG) annotations against the feature's MS/MS.

Everything runs in your browser. Your files are never uploaded.

## When to Use

* Your job searched many libraries and features have several competing hits.
* You want annotations backed by authentic standards to take priority over propagated or computational ones.
* You want to restrict annotations to particular libraries (for example, by compound kind or ionization mode).
* You want a rule-based MS/MS check on bile acid, carnitine or PEG annotations.

## Accessing the App

* URL: [https://apps.gnps2.org/libra](https://apps.gnps2.org/libra)

![](img/metaboapps/8_LiBRA/LiBRA_0.png)

**Figure 1:** LiBRA start page. **Take the tour** (top right) gives a step-by-step walkthrough inside the app.

## Input Requirements

A completed **Everything Bagel** job, given either as a task ID or as files downloaded from it.

For the best results, run the job with:

* all of the libraries in the LiBRA catalog (107 at the time of writing), and
* library search **top-k = 1000**.

Other settings still work, but the app shows warnings. Only hits kept by the original job can be ranked.

## Step-by-Step Instructions

The figures below use the small synthetic dataset behind **Try example**.

### Step 1 - Load a job

Enter the 32-character **Task ID**, choose the **Server** (gnps2.org or beta.gnps2.org) and click **Load job**. Fill in **Dataset** only for per-dataset jobs. To explore without your own data, click **Try example**.

![](img/metaboapps/8_LiBRA/LiBRA_1.png)

**Figure 2:** Loading panel.

With **Cache job data in this browser** ticked, reloading the page skips the download. Use **Reload from GNPS2** to fetch the job again, or **Clear cache** to delete the stored data.

#### Alternative: use downloaded files

Open **Use downloaded files**, drop the files or use **Choose**, then click **Analyze local files**. Only the library annotation table is required.

| File | Needed? | Used for |
| --- | --- | --- |
| `merged_feature_library_search_results.tsv` | Required | The library hits that get ranked |
| `aligned_features_filled.mgf` | For class checks | Bile acid, carnitine and PEG checks |
| `aligned_features_ms2.csv` or `aligned_features.csv` | Optional | Total feature count, unannotated percentage, precursor m/z agreement |
| `submission_parameters.yaml` | Optional | Checking which libraries and top-k the search used |

![](img/metaboapps/8_LiBRA/LiBRA_2.png)

**Figure 3:** Manual upload, showing where each file is found in the job. With a task ID entered, the file names are download links.

### Step 2 - Choose how annotations are selected

**Evidence tier** (default): each feature takes the hit from the highest-priority tier, then the highest cosine within that tier.

![](img/metaboapps/8_LiBRA/LiBRA_3.png)

**Figure 4:** Selection and checks, in Evidence tier mode.

**Selected libraries**: you choose which libraries count. Each feature takes its best hit from them.

* Tick libraries under **Libraries in this job**.
* Use the **compound kind** and **ionization mode** presets to select matching libraries. Switches in the same group add up; the two groups narrow each other.
* By default all selected libraries rank equally and the highest cosine wins. Tick **Use my order as priority** to rank them top-down.

![](img/metaboapps/8_LiBRA/LiBRA_4.png)

**Figure 5:** Selected libraries mode.

**Acquisition mode.** The app tries to detect whether the data were acquired in positive or negative mode. Choosing **Positive** or **Negative** ignores reference spectra from the other mode; **Mixed** applies no filter.

### Step 3 - Set the MS/MS class checks

These checks use MassQL fragmentation patterns to test whether a feature's MS/MS looks like the class.

| Option | Default | Effect |
| --- | --- | --- |
| Bile acids | On | Looks for steroid-core fragment ions. Cholesterol is excluded. |
| Carnitines | On | Looks for headgroup fragments at *m/z* 60.0808, 85.0284 and 144.1019. |
| PEG | On | Looks for the oxonium ion series at *m/z* 89.0597, 133.0859, 177.1121, 221.1383 and 265.1645. |
| Keep trusted-library hits | On | A hit with no pattern match from a library that is not MassQL-derived is kept and flagged instead of removed. |
| Fall back to next hit | Off | A hit with no pattern match is replaced by the next acceptable hit. |

!!! warning
    A pattern match is supporting evidence, not proof of identity, and a missing match does not prove that an annotation is wrong. Features with missing or empty MS/MS count as no match.

The queries can be changed under **Edit queries and read methods**. After any change, click **Apply selection and checks**. Results, downloads and share links reflect the last applied settings.

## Results

### Job checks

Lists anything that limits how far to trust the result, such as a low top-k, libraries missing from the search, or libraries that are not in the tier catalog.

![](img/metaboapps/8_LiBRA/LiBRA_5.png)

**Figure 6:** Job checks.

### Annotation coverage

Shows the number of features, how many have library matches, how many remain after screening, and the breakdown per tier.

![](img/metaboapps/8_LiBRA/LiBRA_6.png)

**Figure 7:** Annotation coverage.

Click **Compare with top cosine** to see what would change if only the single best-cosine hit had been kept.

![](img/metaboapps/8_LiBRA/LiBRA_7.png)

**Figure 8:** Comparison of tier prioritization with top cosine.

### Explore features

Search, filter and sort the selected annotations.

![](img/metaboapps/8_LiBRA/LiBRA_8.png)

**Figure 9:** Feature table.

Click a feature number to see why its hit was selected and all competing hits. Use the left and right arrows to move between features.

![](img/metaboapps/8_LiBRA/LiBRA_9.png)

**Figure 10:** Feature details. Here a Tier 1 hit is selected over a Tier 5 hit with a higher cosine.

## Evidence Tiers

Tier 1 is the most strongly verified. In the app, **What do the tiers mean?** opens this description. Libraries that are not in the catalog are shown as **Unmapped** and cannot be selected by tier.

![](img/metaboapps/8_LiBRA/LiBRA_10.png)

**Figure 11:** Evidence tiers.

The tier assigned to each library is listed in the [LiBRA repository](https://github.com/hannahheathomics/LiBRA-Library-Based-Ranking-of-Annotations/blob/main/about_the_libraries/gnps2_library_descriptions.csv).

## Download and Share

![](img/metaboapps/8_LiBRA/LiBRA_11.png)

**Figure 12:** Export options.

| Button | Contents |
| --- | --- |
| Final annotations TSV | The selected annotation rows, with the original columns |
| Tier key TSV | Each selected feature ID and its tier (plus library columns in Selected libraries mode) |
| Full audit JSON | Every hit, the selection and screening details, queries, source and catalog |
| Bile acids / Carnitines / PEG XLSX | Summary, Kept, Removed and Notes sheets for each class |
| Copy share link | A link that reopens the job and view |

The final TSV is blocked if feature IDs or precursor masses disagree with the feature table. Share links hold settings only: for local files, the recipient needs to load the same files.
