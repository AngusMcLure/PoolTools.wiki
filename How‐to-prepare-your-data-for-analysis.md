### Supported formats  

In order to estimate prevalence with your own data, you must upload tabular data (i.e. spreadsheet). PoolTools currently supports `.xlsx` or `.csv`. If using `.xlsx`, there must be no merged or nested cells. Specifically, datasets must adhere to the [principles of tidy data](https://www.youtube.com/watch?v=oQuupzfX9OQ) for PoolTools to work as intended.

### The minimum required data  

Your data (in `.xlsx` or `.csv`) must have two compulsory columns at minimum. These columns must include the:
1. **Results** per pool
2.  **Number of units** per pool

This example shows a PoolTools-compatible table with the two required columns, and placeholders for additional columns containing added information per pool. Your own data is likely to contain more rows than the example. More comprehensive datasets and templates can be found [here](https://github.com/AngusMcLure/PoolTools/tree/main/data).

| Results | NumInPool | Additional | Columns |
| ------- | --------- | ---------- | ------- |
| 0       | 10        | ...        | ...     |
| 0       | 10        |            |         |
| 1       | 15        |            |         |
| 0       | 12        |            |         |
| 1       | 10        |            |         |

> [!TIP]
> Each row in your table must correspond to one pool. All columns must be named in the first row.

### Required columns

#### Results

Ensure that the results column contains only `0` or `1`, where:
- `0` indicates a pool is _negative_ for the marker
- `1` indicates a pool is _positive_ for the marker

If this data is in presented differently, such as `present` and `absent`, it must be replaced with `0` and `1`.

#### Number of units per pool

This column indicates the number of units sampled in the pool. It must only contain integers. The number of units may vary across pools.

> [!NOTE]
> Column names can be anything. It does not need to be strictly named as `Results` or `NumInPool`, as long as the data is in the correct format

### Optional columns

Additional columns containing information associated with each pool can be included. Some examples include, but are not limited to the:
- sampling location (site, region, coordinates)
- genus/species collected

As many additional columns can be included and in any format (i.e. numerical, text). However, you must ensure that the format data in the column is consistent.  

#### Ensuring data is uniquely identified  

When including nested sampling information (such as when sites were sampled in a village, and villages belong to a broader region), it is critical that each value can be uniquely identified.

In the following example, sampling was conducted at three separate locations for each region A and B. The Site is prefixed with the Region to ensure that each site can be uniquely identified.

| Result | NumInPool | Region | Site |
| ------ | --------- | ------ | ---- |
| 0      | 10        | A      | A-1  |
| 1      | 10        | A      | A-2  |
| 0      | 15        | A      | A-3  |
| 0      | 10        | B      | B-1  |
| 0      | 12        | B      | B-2  |
| 1      | 10        | B      | B-3  |

An alternative is to rename all the sites.

| Result | NumInPool | Region | Site |
| ------ | --------- | ------ | ---- |
| 0      | 10        | A      | 1    |
| 1      | 10        | A      | 2    |
| 0      | 15        | A      | 3    |
| 0      | 10        | B      | 4    |
| 0      | 12        | B      | 5    |
| 1      | 10        | B      | 6    | 

## Where to from here? 🚀  
- [[How‐to analyse pooled data]]
