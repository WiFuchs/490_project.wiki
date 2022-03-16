## Climate Change Displacement
A project by Sarah Hallam and Will Fuchs for CSC 490, Computing and Social Justice

### The Problem
Warmer temperatures over time are changing weather patterns and disrupting the usual balance of nature which is leading to a significant increase in drought and rising sea levels as glaciers and polar ice caps melt. According to NASA, “Scientists have high confidence that global temperatures will continue to rise for decades to come, largely due to greenhouse gases produced by human activities. The Intergovernmental Panel on Climate Change (IPCC), which includes more than 1,300 scientists from the United States and other countries, forecasts a temperature rise of 2.5 to 10 degrees Fahrenheit over the next century.”

### Our Tool
Our tool aims to visualize the impacts that climate change will have on people in different regions. It has two parts the first part overlays population data with drought data and the second part overlays population data with rising sea level data. In both parts, you are able to select a region and see how many people will be affected by climate change in that region. By visualizing this data we hope to make it more apparent just how drastically climate change affects us.

Data
* Terres de Lima L, Fernández-Fernández S, Gonçalves JF, Magalhães Filho L, Bernardes C. Development of Tools for Coastal Management in Google Earth Engine: Uncertainty Bathtub Model and Bruun Rule. Remote Sensing. 2021; 13(8):1424. https://doi.org/10.3390/rs13081424
* Center for International Earth Science Information Network - CIESIN - Columbia University. 2018. Gridded Population of the World, Version 4 (GPWv4): Population Density, Revision 11. Palisades, NY: NASA Socioeconomic Data and Applications Center (SEDAC). https://doi.org/10.7927/H49C6VHW. Accessed DAY MONTH YEAR.
* Abatzoglou, J.T., S.Z. Dobrowski, S.A. Parks, K.C. Hegewisch, 2018, Terraclimate, a high-resolution global dataset of monthly climate and climatic water balance from 1958-2015, Scientific Data 5:170191, doi:10.1038/sdata.2017.191

### Results
Our results visually demonstrate the negative consequences of climate change in both coastal regions and more inland regions. We have made all of our source code public and created two apps that allow non-technical people to explore the data.
* [Source Code](https://code.earthengine.google.com/?accept_repo=users/wifuchs/climate_displacement)
* [Drought Impact Explorer](https://wifuchs.users.earthengine.app/view/drought-impact-explorer)
* [Sea Level Rise Impact Explorer](https://wifuchs.users.earthengine.app/view/sea-level-rise-impact-explorer)

#### Technical Challenges
Sarah: One of the biggest technical challenges I had was getting the population data to properly sum based on the geographic region. Originally we were going to use a data set that represented population as the estimated number of people residing in each grid cell but when we went to calculate the sum the counts were way lower than they should be. We switched the dataset to a dataset that represented population as the estimated number of persons per square kilometer (population_density). From there we just had to change the scale to 1000m and the population count was correct after that.  

Will: I struggled with timeouts and compute limits. Google EE times out after around 5 minutes of computation, and only allows you to process 1e7 pixels at a time under normal circumstances. This meant that we couldn't sum up the number of people impacted by drought / sea level rise worldwide, so we decided to create an interactive tool that people could use to explore the data themselves. When we started this project, I wanted to create something that drives home the impact of climate change on people worldwide. I think that an interactive tool accomplishes this better than an estimation of the number of people impacted worldwide, because it is much more engaging to explore data than to read statistics. So, I think that this technical limitation actually drove us to create a better final product.

#### Most interesting learning outcomes
Sarah: Visualizing the data definitely helps drive home just how impactful climate change is and will continue to be. I was surprised by just how devastatingly high sea levels are projected to get. Especially when you consider just how densely populated some of these coastal cities are (>30% of the world lives in coastal cities). For example, the tip of Vietnam is projected to have a sharp increase in sea level which is going to negatively impact the roughly 24 million people who live there.

Will: I was surprised how much of the world is currently experiencing drought. Our model only calculates the number of people living in areas directly affected by drought, but this is only a subset of the people affected by that drought. If water or food are exported from a drought stricken area, many more people who are not captured in our model will be impacted. Even though our model is a lower bound, some areas still show millions of people experiencing severe drought.

### Contributions
Sarah: Wrote the Sea Level Impact Explorer app.

Will: Wrote the Drought Impact Explorer app.
