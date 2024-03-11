Many pooled surveys employ a hierarchical (clustering) sampling structure. For instance, to conduct a survey in a particular region, samples can be nested within one or more hierarchical levels. The example schematic (**Figure 1**) shows that sampling can occur in  a number of representative villages in the region, followed by a number of representative sites (households) within each village. 

The model is not only restricted to a village/household model, or similar, but can apply for all cases where hierarchical pooled sampling is involved. Such examples include pooled blood sampling and water quality testing for specific markers.    

| ![](https://github.com/AngusMcLure/PoolTools/assets/36436914/01d62206-9af7-472a-a742-ed0797d3b79e) |
|:--:|
| *Figure 1. Example schematic of the sampling in `SimpleExampleData.csv`* |


## Why should you use a hierarchical/clustering model  

If clustering is not accounted for, estimates of marker prevalence will be over-confident. Specifically, the confidence intervals will be too narrow and omit the "true" prevalence value. This can make a practical difference if a decision is required to start/stop an intervention based on finding that the upper confidence interval is above/below a prevalence threshold.

> [!IMPORTANT]
> We recommend to always adjust for hierarchy in your own analyses to minimise overestimating the prevalence confidence intervals

## PoolTestR models  

PoolTools utilises `PoolTestR::HierPoolPrev` and `PoolTestR::PoolPrev` for estimating prevalence in pooled survey data, with and without a hierarchical model, respectively. Mixed-effect models allow users to account for the hierarchical sampling designs that are often employed in surveys. 

Whilst maximum likelihood and bayesian approaches yield similar prevalence estimates, adjusting for hierarchical sampling will:
- Minimise positive bias in the point estimates
- Provide near-complete coverage of the true value (in simulated data)
- Provide over 50% more coverage of the true value compared to the non-hierarchical model

The point estimates of prevalence are usually slightly higher in the hierarchical model than in the non-hierarchical model. This is most notable when there is evidence of substantial correlation between sampled units from the same site cluster (e.g. site or village) and the sample size is small. In this case, the model can't rule out the possibility that sampling missed some of the clusters with the highest prevalence, and so must substantially adjust the prevalence estimate upwards.  

TODO: Explanation of true value coverage?

---  

TODO: Explanation of clustered/unclustered designs, how it will impact survey designs    
