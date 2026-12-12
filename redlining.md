[Home](index.html) | [About](about.html) | [Resume](resume.html) | 
[Redlining](redlining.html) | [NewYorkCity](newyorkcity.html) | 
[Fells](fells.html) | [Pharmacy](pharmacy.html) 


---
# Comparing Present-Day Conditions Across HOLC Grades in Atlanta  
**Tools:** ArcGIS Pro 
**Completed:** September 2026

Combined map of Atlanta, Georgia showing neighborhoods symbolized by redlining grade.  (images/RedliningAtlanta.png) 

## The question 
How do modern conditions differ across Atlanta’s historic redlining grades?

## Data 
Esri Living Atlas of the World. Mapping Inequality Redlining Areas (HOLC, 1935-1940) with 2024 ACS 5-Year estimates and Esri demographic data. Retrieved in ArcGIS Pro.
 

## Method 
Historical HOLC redlining polygons were enriched with ACS demographic data using the Enrich tool in ArcGIS Pro. The data were cleaned and analyzed using scatter plots, a scatter plot matrix, Pearson's correlation, and boxplots to compare present-day conditions across historic redlining grades.

## A design choice I made and why 
I chose to remove rows where the median year structure built was 0 because those records appeared to be data artifacts. Removing them helped ensure that the correlation analysis reflected real neighborhood conditions and produced more reliable results.

## A limitation of this map 
This map cannot tell the reader whether historical redlining directly caused present-day differences in poverty, housing, or internet access. It shows patterns and correlations between HOLC grades and current conditions, but it does not account for all other factors that may have influenced neighborhood change over time.

## What I would do differently 
If I were revising this project, I would include additional socioeconomic variables, such as median household income, to better understand how historical redlining relates to present-day neighborhood conditions.

 --- 
 [Back to all projects](index.html)
