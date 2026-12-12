[Home](index.html) | [About](about.html) | [Resume](resume.html) | 
[Redlining](redlining.html) | [NewYorkCity](newyorkcity.html) | 
[Fells](fells.html) | [Pharmacy](pharmacy.html) 

---


# Covid19 Case Rates: 2020 New York City by Zip Code

**Tools:** ArcGIS Pro, ArcGIS Online, and Excel
**Completed:** September 2026 

![COVID19 case rates by ZIP code in New York City, 2020.  Darker colors indicate higher case rates, lighter colors indicate lower rates.](images/Newyorkcity.png) 


*Interactive version, live as of September 2026 Year: https://rccgis24.maps.arcgis.com/apps/instant/basic/index.html?appid=c6fe4be3061d4b74a3d4095529b9cbb8* 

## The question 
This map displays the spatial distribution of COVID19 case rates in New York City, New York in 2020.

## Data 
COVID-19 ZCTA layer, New York City Department of Health and Mental Hygiene (COVID-19 data) and U.S. Census Bureau, 2020, ArcGIS Pro. 

## Method 
I first used the Catalog pane in ArcGIS Pro to connect to ArcGIS Online and add the COVID-19 ZCTA dataset. Next, I explored the attribute table and used the Symbology pane to create maps showing COVID-19 case counts, case rates, and population density. After analyzing the data, I used the Layout tools to add a title, legend, north arrow, scale bar, and source information before exporting the map as a PDF. Finally, in ArcGIS Online, I used the Styles tools to symbolize the data and created a Swipe App to compare population density and COVID-19 case rates interactively.

## A design choice I made and why 
One design decision I made was to symbolize COVID-19 case rates using graduated colors instead of case counts. I chose this because rates provide a fairer comparison between ZIP codes with different population sizes. Using a light-to-dark color ramp made it easier to identify areas with higher and lower COVID-19 rates across New York City.

## A limitation of this map 
This map shows the geographic distribution of COVID-19 case rates, but it does not explain the underlying causes of those patterns.

## What I would do differently 
If I were to revise this map, I would add socioeconomic data such as income or household characteristics to compare with COVID-19 case rates. This could help provide more context for why some ZIP codes experienced higher rates than others and allow for a deeper analysis of the factors influencing the spread of COVID-19.

--- 
[Back to all projects](index.html)
