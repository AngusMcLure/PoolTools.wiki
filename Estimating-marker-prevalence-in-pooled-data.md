In this tutorial, we will use PoolTools to estimate the prevalence of a marker within a region, and how these change over time. You will be given a mock dataset of presence/absence survey results and use the different models available to estimate prevalence.

### 🪱 Scenario

You have been tasked with estimating the prevalence of lymphatic filariasis (LF; commonly known as elephantiasis) within a region over time. LF infection occurs when filarial parasites are transmitted to humans through mosquitoes. You have been provided with survey results based on tests performed on pooled samples of mosquitos, where each pool is tested for the presence or absence of a LF-causing parasites.

You are required to estimate the prevalence of LF in the population, and provide the following:
- *The prevalence of LF for each Region*
- *The prevalence of LF per year*

### 📄 The dataset

- **Download the `SimpleExampleData.csv` dataset [here](https://github.com/AngusMcLure/PoolTools/blob/main/data/SimpleExampleData.csv)**.

Click on "Download raw data" to save it to your computer.

- **Inspect the spreadsheet** (in i.e. Excel). What columns and information does it contain?

Each row in the spreadsheet contains results for each pool that was tested. 
- Result: indicates whether a LF parasite was detected (1 = present; 0 = absent)
- NumInPool: indicates how many units, i.e. mosquitoes, were included in the pool

The Site, Village, Year and Region are metadata columns that uniquely describe the pool. For more information about the values within these columns, please see the explanation on [[Hierarchical sampling structure]].  

## Analysis 🖩

To get started:
- **Navigate to the Analyse tab**
- **Upload the `SimpleExampleData.csv` file**

Next, we need to specify two columns in the uploaded data:
- **Test results: Result**
- **Number of specimens per pool: NumInPool**

### 📅 Estimating disease prevalence by place and time

We will now estimate the prevalence of LF separately for each region and year.

Under **Stratify data by:** select the checkboxes for:
- **Region**
- **Year**

**Hit Run!**

<details><summary>Show results</summary>
<br>
<img src="https://github.com/AngusMcLure/PoolTools/assets/36436914/466cd443-ad9f-4343-b5c6-47e9ed09cc46">
<br>

</details>

We find that the prevalence (`PrevMLE`) differs across Regions. Interestingly, the marker prevalence is lower across all regions in Year 1, compare to Year 0!

You can further explore the data using the on-screen buttons, such as:
- Showing more results per page
- Sorting columns
- Viewing the next page

Using one of the approaches above, find the row for Year 2 and Region D. What is the estimated prevalence (`PrevMLE`) reported?

<details><summary>Show answer</summary>
<br>
0.0786
<br>
</details>

### 🪜Obtaining more accurate estimates by accounting for hierarchy

So far, we have ignored the hierarchical sampling structure in the survey data (i.e. villages within regions, and sites within villages). Accounting for this structure will aim to minimise the bias and overconfident estimates of prevalence. 

We will repeat the previous analysis, but apply a hierarchical model.
- **Select the checkbox for 'Adjust for hierarchical sampling?'**
- **Drag Village and Site into the 'Hierarchical variables' bucket**

> [!IMPORTANT]  
> Hierarchical variables must be ordered from the largest sampling area, to the lowest (top-down in the bucket). In this example, Village should be placed first, above Site.

**Hit Run!** This analysis will take 1-2 minutes to complete.

<details><summary>Show results</summary>
<br>
<img src="https://github.com/AngusMcLure/PoolTools/assets/36436914/9078b643-47a7-4593-8645-221a008b29ce
">
<br>

</details>

Compare some of the prevalence estimates between the two analyses. Note that the credible intervals (`CrlLow`, `CrlHigh`) are wider than the confidence intervals (`CILow`, `CIHigh`)!  

> [!NOTE]  
> The results will slightly differ each time Bayesian analysis is run in PoolTools due to random numbers being used for part of the calculation 

## Where to go from here? 🚀

- [[Hierarchical sampling structure]]