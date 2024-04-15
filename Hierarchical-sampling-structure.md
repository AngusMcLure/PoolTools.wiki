Many pooled surveys employ a hierarchical (cluster) sampling structure. For instance, to conduct a survey in a particular region, samples can be nested within one or more hierarchical levels. The example schematic (**Figure 1**) shows an example of a three-stage sampling design: In each region a number of villages are selected, and from each village a number of representative sites (households), and at each site a number of units (e.g. mosquitoes, blackflies, or blood samples) are collected.  

The model is not only restricted to a village/household/unit model, or similar, but can apply for all cases where hierarchical sampling frame is involved, and may have fewer levels (e.g. school/unit) or more levels (district/subdistrict/street/unit).

| ![](https://github.com/AngusMcLure/PoolTools/assets/36436914/01d62206-9af7-472a-a742-ed0797d3b79e) |
|:--:|
| *Figure 1. Example schematic of the sampling in `SimpleExampleData.csv`* |


## Why does clustering/hierarchy matter when designing a survey?

The purpose of a survey is to assess the presence/absence or prevalence of the disease from the population of interest, including those individuals that have _not been sampled_. However, to generalise the findings from the sample to the rest of the population, the sample needs to be representative. Simple random sampling is a common way of getting a representative sample but is often logistically impractical. It is often easier to choose a number of clusters (households, locations, workplaces) and sample units (mosquitos, blood samples) from them. Done correctly, cluster sampling still can result in a representative sample. However, units within a cluster are usually more similar to each other than they are to units from other clusters (intra-cluster correlation), making it harder to generalise the rest of the population (which are mostly at the _unsampled_ clusters).

Consequently, to achieve a given degree of precision requires a larger sample size if using a cluster survey compared to a simple random survey. The ratio of the sample size required is called the design effect. The larger the design effect, the more units need to be sampled. The design effect is larger if:

* there is a high degree of correlation between units sampled from the same cluster
* only a few clusters are selected
* many units (e.g. mosquitos) are sampled from each cluster
* many units are placed in each pool
* many or most clusters only have a single pool


## Why does clustering/hierarchy matter when analysing a survey?

When estimating prevalence from a survey with a hierarchical/cluster structure, but this structure is not accounted for, estimates of marker prevalence will be over-confident. Specifically, the confidence intervals will be too narrow and are much more likely to omit the "true" prevalence value. This can make a practical difference if a decision is required to start/stop an intervention based on finding that the upper confidence interval is above/below a prevalence threshold. This effect will be more noticeable when:

* there is a high degree of correlation between units sampled from the same cluster
* only a few clusters are selected
* many units (e.g. mosquitos) are sampled from each cluster
* many units are placed in each pool
* many or most clusters only have a single pool

However, even surveys with large sample sizes collected from a large number of sites, with more than one pool per site should still be analysed with using a method that takes any clustering into account

> [!IMPORTANT]
> We recommend to always adjust for clustering in your own analyses if you've used a cluster/hierarchical sampling design. If you do not adjust for clustering, your confidence intervals will be too narrow.

## Under the Hood

PoolTools utilises `PoolTestR::HierPoolPrev` to estimated prevalence adjusting for hierarchical/cluster survey designs and `PoolTestR::PoolPrev` if not adjusting for this. `PoolTestR::HierPoolPrev` uses a random-effect model for the prevalence in each of clusters to estimate prevalence at each cluster, the degree of correlation between units in a cluster, and the uncertainty in the estimate. 

The point estimates of prevalence are usually slightly higher in the hierarchical model than in the non-hierarchical model. This is most notable when there is evidence of substantial correlation between sampled units from the same site cluster (e.g. site or village) and the sample size is small. In this case, the model can't rule out the possibility that sampling missed some of the clusters with the highest prevalence, and so must substantially adjust the prevalence estimate upwards.  


TODO: Explanation of clustered/unclustered designs, how it will impact survey designs    
