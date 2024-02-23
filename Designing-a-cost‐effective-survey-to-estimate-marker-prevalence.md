In this tutorial, we will use PoolTools to design a cost-effective survey. The survey aims to estimate the prevalence of a vector-borne disease. We will explore how to do this using two different collection approaches. 

### 🦟 Scenario 
You have been tasked with planning a survey to determine the prevalence of malaria (the unit) in a region. One option is to sample all mosquitos you find, and check to see if malaria is present. Consider - 100 mosquitos are caught, and you find that malaria is present in 2. The prevalence of malaria based on this sample is 2%! 

However, testing every individual mosquito is time-consuming and costly.

It is far more cost-efficient if mosquitos were pooled, and each pool was tested for malaria. To proceed with the survey, we first need to know:
- *How many pools should be tested?*
- *How many mosquitos should be included per pool?*

We will use PoolTools to identify the most cost-effective solution to this.

### 🧾 Test details  

You have been provided with the details of the test that will be used for the survey. Below are the costs required to test each unit (mosquito), pool, and cluster.

| Unit                  | Cost |
| --------------------- | ---- |
| Per unit (mosquito)   | $2   |
| Per pool              | $5.5 |
| Per cluster           | $10  |
| Per collection period | $8.5 |

From previous surveys and trials, we also know how effective the test is. Described is the prevalence of malaria in the region and how correlated the prevalence is across pools. The test is able to correctly identify all mosquitos that do not carry malaria (sensitivity), but might miss 1% of mosquitos carrying it (specificity).

| Metric                     | Probability |
| -------------------------- | ----------- |
| Prevalence                 | 0.5%        |
| Within-cluster correlation | 10%         |
| Sensitivity                | 100%        |
| Specificity                | 99%         |

Now, let's use PoolTools to identify the best survey design!

## Finding the best designs 🔎

First, **navigate to the Design tab**.

Then, input the following options for each drown-down box:
- **Survey objective: Estimate prevalence**  
- **Survey mode: Identify cost-effective designs**  

### 🔢 Survey design with a set number of samples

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
<img src="https://github.com/AngusMcLure/PoolTools/assets/36436914/becfdd5f-4f5f-4721-b63e-bdc9814a6540">
<br>
</details>  

No changes are required in the next prompt, as the default values for **Prevalence** and **Within-cluster correlation** are the same as the test provided.

Next, we need to check that the **Sensitivity** and **Specificity** are correct. 
- **Click on Advanced settings** to reveal more options
- **Select the correct Specificity option (99%)**

The remaining options under Advanced settings can be left as is. **Max units per pool** and **Max pools per cluster** are used to limit the runtime of the calculation.

We are now ready to run the test - hit **Run!**

Allow a few seconds for the test to run. You should receive the results below.

<details><summary>Show results</summary>
<br>
<blockquote>
For the given inputs, the optimal design is to sample 12 units per collection site, across 2 pools with 6 units each pool.
</blockquote>
<br>
</details>

### ⌛ Survey design with a set time frame 

In this approach, we will design a cost-effective survey that provides a bit more flexibility by allowing collection to occur multiple times.

First, configure the settings:
- **Collection strategy: Fixed sampling period**
- **Pooling strategy: Max size** 
- **Catch mean: 10**  
- **Catch variance: 13**

Next, input the remaining settings from the previous approach.

Hit **Run!** (This analysis may take a few minutes to complete.)

<details><summary>Show results</summary>
<br>
<blockquote>
<p>For the given inputs, the optimal design is to distribute units in pools of size 5 with any remainder placed in a single smaller pool.</p>
<p>Sampling should be conducted over 1 collection period.</p>
<p>We expect an average of 10 units caught per cluster (variance: 11 ).</p>
</blockquote>
</details>

## Where to go from here? 🚀

- [[Pooling strategies]]