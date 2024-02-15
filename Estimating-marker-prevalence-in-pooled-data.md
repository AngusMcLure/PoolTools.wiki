In this tutorial, ...

### 🪱 Scenario
TODO: Decide on one, not malaria, LF?

### 📄 The dataset

TODO: Overview of data
TODO: Image of villages and pools etc.

**Inspect the spreadsheet** (in i.e. Excel). What columns and information does it contain?

<details><summary>Show columns</summary>
<br>

| Column name | Description                                          |  
| ----------- | ---------------------------------------------------- |  
| NumInPool   | The number of units collected in the pool; pool size |  
| Site        |                                                      |  
| Village     |                                                      |  
| Year        | Collection year (starts at 0)                        |  
| Region      |                                                      |  
| Result      | 0 = negative for marker; 1 = positive for marker     |  

<br>
</details>

TODO: Note on sampling structure, or link to explainer [[Hierarchical sampling structure]]

## Analysis 🖩

To get started:
- **Navigate to the Analyse tab**
- **Upload the `SimpleExampleData.csv` file**

Next, we need to specify two columns in the uploaded data:
- **Test results: Result**
- **Number of specimens per pool: NumInPool**

### 📅 Estimating disease prevalence by place and time

We will now estimate the prevalence of X separately for each region and year.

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
- Showing more entries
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
> Hierarchical variables must be ordered from the highest to lowest level (top-down in the bucket). In this example, Village should precede Site.

**Hit Run!** This analysis will take 1-2 minutes to complete.

<details><summary>Show results</summary>
<br>
<img src="https://github.com/AngusMcLure/PoolTools/assets/36436914/9078b643-47a7-4593-8645-221a008b29ce
">
<br>

</details>

Compare some of the prevalence estimates between the two analyses. Note that the credible intervals (`CrlLow`, `CrlHigh`) are wider than the confidence intervals (`CILow`, `CIHigh`)!

## Where to go from here? 🚀

- [[Hierarchical sampling structure]]