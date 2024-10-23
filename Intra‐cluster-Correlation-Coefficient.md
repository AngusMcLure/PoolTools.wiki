PoolTools provides options to adjust for clustering/hierarchical sampling when estimating prevalence.

>[!NOTE]
> See [Hierarchical sampling structure](https://github.com/AngusMcLure/PoolTools/wiki/Hierarchical-sampling-structure) to learn about clustering/hierarchical sampling.

# Intra-cluster Correlation Coefficient
When estimating prevalence using a clustered or hierarchical sampling structure, PoolTools returns the estimated ICC or _intra-cluster correlation coefficient_ for each variable in the clustering/hierarchical sampling scheme.

ICC is a measure of the similarity or relatedness of clustered data. The ICC compares the variance within clusters to the variance between clusters. 

Estimated ICC values range from 0 to 1. As the ICC value increases, the similarity between clusters increases. An estimated ICC value of 1 indicates that all responses within a cluster are identical (i.e., that there is no within-cluster variance). A small ICC value indicates that within-cluster variation is much larger than between-cluster variation. An estimated ICC value of 0 indicates that the clusters are independent (i.e., have no correlation).

The ICC value returned by PoolTools is an estimate of the true ICC value. To summarise the uncertainty associated with the estimated ICC, PoolTools also returns the Upper and Lower Credible Intervals (95%) for each estimated ICC value. 

## Estimating ICC values
To use this option in PoolTools, navigate to "**Analyse**" and select the checkbox for "**Cluster/hierarchical sampling?**". Drag and drop the clustering/hierarchical variables into the "**Hierarchical variables**" box, ordering them from largest sampling area (at the top) to smallest sampling area. 

## Example
The final example in the [Analysis tutorial](https://github.com/AngusMcLure/PoolTools/wiki/Estimating-marker-prevalence-in-pooled-data) uses the [SimpleExampleData.csv dataset](https://github.com/AngusMcLure/PoolTools/blob/main/data/SimpleExampleData.csv) to estimate prevalence accounting for clustered/hierarchical variables. 

The example describes estimating prevalence while stratifying for Year and Region, and applying a hierarchical sampling scheme to Village and Site. 

To replicate this analysis in PoolTools:
* "**Analyse**" tab
* "**Upload data**" > SimpleExampleData.csv
* "**Test result**" > `Result`
* "**Number of units per Pool**" > `NumInPool`
* "**Stratify data?**" > Select checkbox. Select `Year` and `Region`
* "**Cluster/hierarchical sampling?**" > Select checkbox. Drag `Village` and `Site` into the "Hierarchical variables" box, with `Village` at the top.
* Click "**Estimate prevalence**"
* Wait 1-2 minutes for the analysis to complete

The output looks like this:
<img width="1158" alt="Output data frame after estimating prevalence from SimpleExampleData with a stratification and hierarchical structure" src="https://github.com/user-attachments/assets/2d02a4c3-d254-4314-8906-9e29c0975fc7">

For each of the hierarchical variables selected (`Village` and `Site`), PoolTools outputs three columns:
* ICC
* Lower Credible Interval (95%)
* Upper Credible Interval (95%)

## Publishing ICC values
Estimated ICC values are calculated by [PoolTestR](https://github.com/AngusMcLure/PoolTestR). If you publish an analysis using ICC values, please cite both [PoolTools](https://github.com/AngusMcLure/PoolTools) and [PoolTestR](https://github.com/AngusMcLure/PoolTestR).

## Display settings 
When the "Decimal places (prevalence)" setting is set to 1 or 2 decimal places, the estimated ICC values and credible intervals may be displayed in scientific notation. This can make comparing values across rows difficult. 

Increasing the number of decimal places to display will change the format of these columns from scientific to decimal notation. For the [SimpleExampleData.csv dataset](https://github.com/AngusMcLure/PoolTools/blob/main/data/SimpleExampleData.csv), 3 decimal places is sufficient to display the ICC columns in decimal format.

>[!IMPORTANT]
> The "Prevalence per value" option within "Display settings" does not impact the value of ICC columns.