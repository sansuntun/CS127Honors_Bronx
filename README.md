# CS127Honors_Bronx

Have you ever wondered if the neighborhood where you grew up will shape your outcomes in life? We can begin to answer this through the Opportunity Atlas, a free and interactive database that tabulates the economic outcomes of children whose parents' income was at the 25th percentile. It looks at outcomes such as income, employment, and incarceration rates based on the neighborhoods where children grew up. The purpose of the Opportunity Atlas is to provide information about what influences upward mobility by comparing areas that are geographically in proximity to each other, but produce different outcomes for children. 

## kfr_pooled_pooled_p25-Bronx:

Summary Statistics for kfr_pooled_pooled_p25- Bronx:

|---|---|
| count | 328.0000 |
| mean  |  0.4049  |
| std   |  0.0598  |
| min   |  0.2893  |
| 25%   |  0.3635  |
| 50%   |  0.3900  |
| 75%   |  0.4302  |
| max   |  0.6208  |

## Map of Mobility Outcomes in the Bronx

<dl>
<iframe src="Bronx_Map.html" width="600" height="400" frameborder="0"
  marginwidth="0" marginheight="0" allowfullscreen></iframe>
</dl>
  
![Bronx Map](Bronx_Map.svg)

## Tract Pair with the Largest Income Gap 

* Largest-gap pair: Tract 35600 (kfr = 0.39485767 ) and tract 31400 (kfr = 0.60382378 )
* Tracts analyzed:  328
* Neighbor pairs (<= 1 km):  2417
* Max gap:  0.20896611000000004
* Pairs with gap >= 0.20: 2
* Pairs with gap >= 0.30: 0
* Top pair distance:  0.9997996408421445 km

## Borough Data Analysis

![Bronx Distribution Plot](Bronx-Distribution.png)

We created a custom Python dictionary that maps our dataset’s tract IDs to six Bronx neighborhoods like Pelham Garden and Pelham Pkwy, giving us a new neighborhood variable for borough-wide summary statistics and subgroup comparisons. Through the variable kfr_pooled_pooled_p25, we found that children from poor households across 328 Census tracts, reach around the 39th to 40th percentile by age 35 (mean 0.4040, median 0.3900), with a wide range from 0.2893 to 0.6208 showing significant differences between those doing poorly and those doing well.

![Mobility Outcomes Plot](Moboutcomes-Bronx.png)

We created a box plot that summarizes the distribution of kfr mobility outcomes in the bronx, showing a median around 0.398 inside a small interquartile box, with a lower whisker extending down to about 0.299 for the lowest opportunity tracts and an upper whisker reaching above 0.50 alongside outliers above 0.62. These outlier tracts reveal that economic mobility for a child is very much dependent on where they grow up, raising the question of how individual neighborhoods within the Bronx stack up against these overall borough trends?  

![Neighborhoods Boxplot](Neighborhood-Bronx.png)

We created another box plot that represents extreme levels of stratification and geographic disparity within the Bronx, where our focus neighborhoods of Pelham Gardens (median 0.48) and Pelham Pkwy (median 0.45) perform quite well alongside Riverdale (median above 0.50) while neighborhoods like Longwood and Belmont have severely subdued medians below 0.38. Longwood has an extremely narrow box plot that indicates consistent opportunity throughout all its tracts, whereas Pelham Gardens displays a wider spread that reveals that even with a higher-performing neighborhood, individual tracts experience more varied socioeconomic outcomes. 


![Mobility Outcomes by Neighborhoods](MO-Neighborhood.png)

We created a histogram overlaying mobility outcomes by neighborhood, showing Riverdale on the right (tracts fall between 0.45 to 0.60) and Pelham Gardens and Pelham Pkwy in the upper-middle range (0.40 to 0.55), while Longwood and Belmont are squeezed on the left below the 0.40 mark. This clear separation proves that neighborhood boundaries serve as powerful spatial dividers, determining whether a community’s traits mirror city-wide opportunity trends or fall well below them. 


![Neighborhood Stats](Scores.png)

We created side-by-side bar graphs comparing average adult income ranks and internal standard deviations across neighborhoods, showing Riverdale (0.5072), Pelham Gardens (0.4763), and Pelham Pkwy (0.4463) far above the 0.405 borough mean, while Belmont (0.3787) and Longwood (0.3480) fall behind. Meanwhile, Pelham Gardens shows the highest interval variation (0.0751 std) from varied housing and economic status, contrasting with neighborhoods facing systematic economic stagnation caused by disinvestment, redlining, and mid-century urban planning. 


![Economic Mobility Across Bronx Census Tracts](heatmap.png)

We created a geographic color-coded scatter map plotting Bronx Census tracts by latitude and longitude on a red-to-green income rank scale (kfr_pooled_pooled_p25), revealing high mobility green clusters (above 0.45 and 0.50) in the northern and northeastern parts like Pelham Gardens, Pelham pkwy, and Riverdale, while shifting to darker red low-opportunity tracts (under 0.37) in Longwood and the South Bronx. This clear spatial divide proves that economic opportunity strictly follows geographical lines rather than occurring randomly, where a child raised in Pelham Gardens (Tract 31000) reaches an income rank near 0.48 compared to 0.34 in Longwood (Tract 11900), showing that the neighborhood in which you are raised heavily influences your future outcome. 


## Neighborhood Links

[Ayesha](https://ayeshashahiddd.github.io/csci127Honors_PelhamGardens.github.io/)
<br>
[Sansu](https://sansuntun.github.io/CS127Honors-PelhamParkway/)
