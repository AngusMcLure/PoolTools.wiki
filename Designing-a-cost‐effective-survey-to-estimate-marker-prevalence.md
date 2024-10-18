In this tutorial, we will use PoolTools to design a cost-effective survey. The survey aims to estimate the prevalence of a vector-borne disease. We will explore how to do this using two different collection approaches. 

### :mosquito: Scenario 
You have been tasked with planning a survey to determine the prevalence of malaria in mosquitos (the unit) in a region. One option is to sample all mosquitos you find and check to see if malaria is present. Consider - 100 mosquitos are caught, and you find that malaria is present in 2. The prevalence of malaria based on this sample is 2%! 

However, testing every individual mosquito is time-consuming and costly.

It is far more cost-efficient if mosquitos are pooled, and each pool was tested for malaria. To proceed with the survey, we first need to know:
- *How many pools should be tested from each cluster (sampling site)?*
- *How many mosquitos should be included per pool?*

We will use PoolTools to identify a cost-effective design.

### :page_facing_up: Test details  

You have been provided with the details of the test that will be used for the survey. Below are the costs required to collect each unit (mosquito), test each pool, and set up sampling at each cluster (collection site).

| Unit                  | Cost |
| --------------------- | ---- |
| Per unit (mosquito)   | $1.2 |
| Per pool              | $9.8 |
| Per cluster           | $97  |
| Per collection period | $45  |

From previous surveys and trials, we have a rough idea of how common malaria might be in the mosquitos (prevalence) and how correlated infection is at sampling sites (within-cluster correlation). We also know how accurate the test is. The test is able to correctly identify all mosquitos that *do not* carry malaria (specificity) but misses 10% of mosquitos that *do* carry malaria (sensitivity).

| Metric                     | Value       |
| -------------------------- | ----------- |
| Prevalence                 | 0.5%        |
| Within-cluster correlation | 10%         |
| Sensitivity                | 90%         |
| Specificity                | 100%        |

Now, let's use PoolTools to identify the best survey design!

## :detective: Finding the best designs

First, **navigate to the Design tab**.

Then, input the following options for each drown-down box:
- **Analysis mode: Identify cost-effective designs**  
- **Survey objective: Estimate prevalence**  

### :1234: Survey design with a set number of samples

In this approach, we will design a cost-effective survey that will provide:
- The total number of mosquitos to catch
- The number of pools to use
- The number of mosquitos to catch per pool

To configure the app to use this approach
- **Set Collection strategy: Fixed sample size**
- **Clustered design?: ✔**  

Once all four options have been selected, you will be presented with a **Costs** section. 
- **Input the costs from the table provided above**

<details><summary>Check inputs</summary>
<br>
<img src="https://github.com/AngusMcLure/PoolTools/assets/36436914/ce062e3d-04c7-4211-83fa-039539b454ee">
<br>
</details>  


No changes are required in the next prompt, as the default values for **Prevalence** and **Within-cluster correlation** are the same as the test provided.

Next, we need to check that the **Sensitivity** and **Specificity** are correct. 
- **Click on Advanced settings** to reveal more options
- **Select the correct Sensitivity option (90%)**

The remaining options under Advanced settings can be left as is. **Max units per pool** and **Max pools per cluster** are used to tell the programme if there any practical or technical limits to the size of pools or number of pools per cluster (and to limit the runtime of the calculation). Leave these as is for now.

We are now ready to run the test - hit **Run!**

Allow a few seconds for the test to run. You should receive the results below.

<details><summary>Show results</summary>
<br>
<blockquote>
For the given inputs, the optimal design is to sample 28 units per collection site, across 4 pools with 7 units each pool.
</blockquote>
<br>
</details>

### :hourglass_flowing_sand: Survey design with a set time frame 

In the previous approach we assumed that you could fix the same size ahead of time (e.g. as may be possible if using human landing catches and moving to a collection site each once the required number of mosquitos have been caught). However, often collection occurs for a fixed period of time (e.g. overnight or a 24-hour period) and we don't know how many mosquitos we'll catch in a sampling period. Moreover, the number will vary from between one collection site and other. We want to design a cost-effective survey by choosing:
- the number of collection periods (e.g. days or nights)
- and how to pool any mosquitos that have been caught

First, configure the settings:
- **Collection strategy: Fixed sampling period**
- **Pooling strategy: Max size** 
- **Catch mean: 10**  
- **Catch variance: 13**


<details><summary>Show results</summary>
<br>
<blockquote>
<p>For the given inputs, the optimal design is to distribute units in pools of size 5 with any remainder placed in a single smaller pool.</p>
<p>Sampling should be conducted over 2 collection period.</p>
<p>We expect an average of 20 units caught per cluster (variance: 26 ).</p>
</blockquote>
</details>

## :rocket: Where to go from here?

- [[Pooling strategies]]