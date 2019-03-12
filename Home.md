> # Co-Relations between Chicago Violations


### Andrew Weathers
### Madhumita Krishnan
### Siddhant Aggarwal
***

# Introduction and Motivation
The cities across the world are some of the places with highest crime rates. 
It seems pragmatic when we realize such areas also some of the most densely populated regions on Earth. 
Thus, for this project, we study the case of city of Chicago. 
We observe that city of Chicago has quite updated information on speeding violations, car crashes, traffic violations, crimes etc. 
For this project we choose two datasets. The first being a four record from 2013-2017 on speeding violations in Chicago. The second dataset is a same timeline record of car crashes that have occurred in Chicago.

# Data Description
The analysis has been performed using two datasets. The first dataset is about the speeding violations caught across 150+ cameras in Chicago. The second dataset relates to car crashes in Chicago within the same time frame. The former is clustered around the camera points. The latter is spread out widely across the city of Chicago.
Former has a list of more than 150,000 speeding violations and the latter consists upwards of 220,000 car crashes over the same time period.

Both the datasets have been obtained from https://cityofchicago.org. 

They can be accessed at the following links:

https://data.cityofchicago.org/Transportation/Speed-Camera-Violations/hhkd-xvj4

https://data.cityofchicago.org/Transportation/Traffic-Crashes-Crashes/85ca-t3if

# Pre-Processing and Data Cleaning
The data consists of multiple attributes like Longitude, Latitude, device condition, weather condition, camera ID, address, Date and time etc. The main focus relied on making an understanding of the given details and how they can be put together using information from both the datasets. The datasets had some attributes common such as longitude and latitude.
In Data Cleaning and pre-processing, we cleared some redundant values (eg. a camera ID was mentioned twice, some columns such as device condition in crash). Also, time and year both were used in a single column in crashes dataset vs just date as a parameter in column of speed violations. 
In pre-processing, we remove such unnecessary features from the data. 

We add a "Type" feature to the data to distinguish between crash and speeding violations. We then aggregate the data frames using the unique identifiers; latitude and longitude in this case.
We needed to count the number of speeding violations for each camera for which we added them using aggregate function. For every camera, we also needed to calculate the number of crashes which have that camera as the nearest one. This could help us bring the relation better for every camera to compare their number of speeding violations and number of vehicle crashes.

We formulate an equation to derive distance in kilometers given the latitude-longitude between car crash and camera coordinate. We work around with various values of distances from the speeding violation detection camera to deduce the impact on the frequency of car crashes around it. 
We then write the modified clear data into a new file to work our models on.

# Exploratory Data Analysis
In EDA, we plot various graphs to analyze details and relations.

Some of our EDA analysis includes:

* Finding out the streets using the address attribute, which have the most number of crashes. 
* Finding the cameras which have most number of speeding violations.
* The most common speeding violation count given the camera.
* Plotting the speeding violations vs camera crash graph.
* Distance wise plotting of car crashes at 1km range and 3km range from the camera.

# Data Science Model
We use various data science models to find results. They include:
* Linear Regression
Non-Linear models like 
* Polynomial regression
* Smoothing splines 
* Regression Splines

# Model Evaluation
Using Linear and other Non-Linear regression techniques, we attempted to predict a relation between a crash and its distance from a speed detection camera. 
Using Regression splines we could predict how far a crash occurred from a 
camera (critical distance at 1 Km).
We make a prediction for 1Km range around speeding cameras. It is predicted that, on an average, 126 crashes shall take place per day.

The results for Linear Regression using 
Lasso were found to be
* MSEImprovement- 26.76% 
* lassoMSE- 37090.46 
* nullMSE- 50647.48

# Results

We used Non-Linear models and found using R-squared values and p-values that the co-relation was insignificant.
Using Cubic Spline Model, we found the co-relation to be maximal but still insignificant.