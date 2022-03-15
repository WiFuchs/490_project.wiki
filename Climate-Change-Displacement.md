## Climate Change Displacement
A project by Sarah Hallam and Will Fuchs for CSC 490, Computing and Social Justice

### The Problem
Warmer temperatures over time are changing weather patterns and disrupting the usual balance of nature which is leading to a significant increase in drought and rising sea levels as glaciers and polar ice caps melt. According to NASA, “Scientists have high confidence that global temperatures will continue to rise for decades to come, largely due to greenhouse gases produced by human activities. The Intergovernmental Panel on Climate Change (IPCC), which includes more than 1,300 scientists from the United States and other countries, forecasts a temperature rise of 2.5 to 10 degrees Fahrenheit over the next century.”

### Our Tool
Our tool aims to visualize the impacts that climate change will have on people in different regions. It has two parts the first part overlays population data with drought data and the second part overlays population data with rising sea level data. In both parts, you are able to select a region and see how many people will be affected by climate change in that region. By visualizing this data we hope to make it more apparent just how drastically climate change affects us.

Data
* The sea level data is a Bathtub Model based on the uncertainty of projections (year 2081-2100) of the sea-level rise impact module of TerrSet-Geospatial Monitoring and Modeling System software (Clark Labs, 2020)
* The population data is from NASA SEDAC at the Center for International Earth Science Information Network
* The Drought data was provided by UC Merced Climatology Lab.

[Google Earth Engine Project](https://code.earthengine.google.com/?accept_repo=users/wifuchs/climate_displacement)

### Results
Our results visually demonstrate the negative consequences of climate change in both coastal regions and more inland regions. 

#### Technical Challenges
Sarah: One of the biggest technical challenges I had was getting the population data to properly sum based on the geographic region. Originally we were going to use a data set that represented population as the estimated number of people residing in each grid cell but when we went to calculate the sum the counts were way lower than they should be. We switched the dataset to a dataset that represented population as the estimated number of persons per square kilometer (population_density). From there we just had to change the scale to 1000m and the population count was correct after that.  

#### Most interesting learning outcomes
Sarah: Visualizing the data definitely helps drive home just how impactful climate change is and will continue to be. I was surprised by just how devastatingly high sea levels are projected to get. Especially when you consider just how densely populated some of these coastal cities are (>30% of the world lives in coastal cities). For example, the tip of Vietnam is projected to have a sharp increase in sea level which is going to negatively impact the roughly 24 million people who live there.

### Contributions
Sarah: Wrote the Sea Level Displacement app
Will: Wrote the Drought Displacement app
