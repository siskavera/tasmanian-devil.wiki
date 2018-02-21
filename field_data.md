# Field data for demographic parameters
To set the local demography, we used the birth and death rates in an age-structured model with five yearly age classes, as estimated from current knowledge of devil life history and some basic modelling by [Beeton and McCallum, 2011](https://doi.org/10.1111/j.1365-2664.2011.02060.x)

|                    |0-1 year-old   |	1-2 year-old	| 2-3 year-old | 3-4 year-old | 4< year-old |
|--------------------|---------------|---------------|---------------|--------------|-------------|
|Birth rate [1/year] |	0            |	0.13         |	1.3	         | 1.65	         | 1.21       |
|Death rate [1/year] | 0.1925703	   | 0.1904623     | 0.1610143     | 0.1491002	   | 0.3277331  |

We also used published data to set some spatial characteristics of the model. We used the probability of occurrence of Tasmanian devils in 1 km2 blocks, presented by [Hawkins et al., 2006](https://doi.org/10.1016/j.biocon.2006.04.010), as a proxy for the pre-disease population density. This density map was predicted by species environmental domain analysis on the basis of results from a combination of presence survey techniques, and adapted from [Jones & Rose](https://trove.nla.gov.au/work/22862526?selectedversion=NBD13173214). We then scaled these densities such that the overall pre-disease population size of devils in Tasmania was 60,000 (Nicolas Beeton, PhD thesis).

Last, to obtain estimates of the ratio of disease transmission rates between different age classes, we used published scaling factors from [Beeton and McCallum, 2011](https://doi.org/10.1111/j.1365-2664.2011.02060.x). Animals below 1 year-old were not susceptible or infectious, the rate for those in the 1-2 year-old age class were scaled by a factor of 0.602, while the rest of the age classes had the same rate.

