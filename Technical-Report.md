# S K Y F A L L

## Analyzing the Impacts of Weather on Crime

### Team Members:
* Allessandra Quevedo (allymdq@uw.edu)
* Bradley Wilson (bradlw12@uw.edu)
* Ash Shah (ashni@uw.edu)

Info-201: Technical Foundations of Informatics  
The Information School  
University of Washington  
Autumn 2019

### 1.0 Introduction

#### 1.1 Problem Situation

We want to analyze the frequency of crime in big cities, as it relates to weather patterns at the time. Seattle has a high crime rate and as residents of the city, it is important that we understand the patterns. Additionally, we wanted to look at similar comparisons between crime and weather in other large metropolitan cities in the US, namely, Chicago, Boston, Austin, and Denver. All of these cities have a varied weather pattern, seeing all ranges of temperatures. This kind of data can also be helpful to law enforcement officials and others to predict crime rate fluctuations. Crime is directly correlated to safety and we need to understand one to ensure the other. 

#### 1.2 What is the Problem

We will explore the weather patterns of major cities in the United States and the crime rates that occur within those cities in attempt to study whether the amount of crime is affected by the weather. 

#### 1.3 What does it matter?

Crime rate is not a constant, straight line. Just like most phenomena, crime fluctuates. One day may break record highs, the next may break record lows. Therefore, in an effort to minimize crime, one must understand the factors behind its rise and fall. Toning in on weather patterns and its effect on crime rate will provide more understanding behind crime deterrences. The more crime deterrences are understood, the more we can do to prevent crime from happening.

#### 1.4 How will it be addressed?

We intend to study crime patterns in Seattle and see if there is a correlation between crime statistics and weather patterns. Both crime and weather are broad, umbrella terms encompassing a large array of items, we want to narrow down on these and focus on specific crimes and their frequencies in harsher weather conditions, such as storms and heavy snowfall, as opposed to their rates during other seasons.

We did this by obtaining weather and crime datasets for the five cities we chose. We then filtered them to only include the data from January 1st 2018 to December 31st 2018. We standardized all the data sets to contain the same five variables: type of offense, date, latitude, longitude, and incident number.

Our first set of visualizations contains maps of the five cities in question. The user can then select the weather or max temperature and the system will choose a day that matches that description and display the crime distribution on that day. 

This data could be useful to a plethora of people from civilians who can use it to be more mindful of crime patterns in their area as well as law enforcement who can use it to potentially develop more refined predictive models.

### 2.0 Research Questions

* What type of weather, if any, deters crime from happening?  
  * Does heavy precipitation deter crime from happening?
  * At what temperature does crime rise and fall?
* Are certain types of crimes more likely to occur in particular weather patterns?
  * Are there higher rates of robberies on days with higher temperatures?


### 3.0 Possible Data Sets


##### Weather Data Sets  

* The [data sets](datasets/Weather_Data.csv) that we will be using to study this are from the NOAA that outline precipitation, temperature, snowfall, and other weather conditions over a period of one year in Seattle. 15 attributes, thousands of observations. 

* **insert words and other stuff**
  
##### Crime Data Sets  

* The second data sets that we will be using outline crime reports from five major cities: [Seattle](https://data.seattle.gov/Public-Safety/Crime-Data/4fs7-3vj5), [Boston](https://data.boston.gov/dataset/crime-incident-reports-august-2015-to-date-source-new-system/resource/12cb3883-56f5-47de-afa5-3b1cf61b257b), [Denver](https://www.denvergov.org/opendata/dataset/city-and-county-of-denver-crime), [Chicago](https://data.cityofchicago.org/Public-Safety/Crimes-2001-to-present/ijzp-q8t2), and [Austin](https://data.austintexas.gov/Public-Safety/Crime-Reports-2018/vmn9-3bvu). 

* Each individual data set was extremely large and had to be filtered down to a subset. The data sets were filtered to include only information from 2018. Additionally, columns were filtered and renamed so as to maintain a standard across all five data sets. Each data set varied in length when first downloaded depending on the range of its data, for example, the Denver data set was reduced from about 500,000 rows down to about 69,000. Data points with missing information were omitted. 

* The crime data sets all differ in what they consider a crime, with some choosing to omit crimes involving juveniles or sexual assault.

### 4.0 Information Visualizations

![](https://scx2.b-cdn.net/gfx/news/2018/2-violentcrime.jpg) 


Figure 1: Typical two-dimensional graph with two lines. One represents the crime rate over time, the other represents the weather for that particular day measured in temperature, precipitation, etc.(Source: Harp)

![](https://ggwash.org/images/posts/200806-seattlewalkscore.png)

Figure 2: Heat maps of Seattle demonstrating the crime rate on a particular day with a particular weather pattern. The heat map changes as new weather types are selected. (Source: GGWASH)


### 5.0 Technical Description of the Shiny Application

**insert words and other stuff**

### 6.0 Conclusion

**insert words and other stuff**

---

### References

[1] Ryan D. Harp et al, The Influence of Interannual Climate Variability on Regional Violent Crime Rates in the United States, GeoHealth (2018). https://phys.org/news/2018-11-violent-crime-warmer-winters.html.

[2] Alpert, David. “WalkScore Heat Maps.” Greater Greater Washington, 13 June 2008, https://ggwash.org/view/498/walkscore-heat-maps.

Crime Reports in Seattle per day - [Dataset](https://data.seattle.gov/Public-Safety/Crime-Data/4fs7-3vj5)

Weather Statistics per day at a certain location tags in the Seattle Area - [Dataset](datasets/Weather_Data.csv)

### Appendix 1: Data Dictionary

##### Weather Data Sets

|Variable Name | Description | Data Type | Measurement Type 
|    :----:    |    :----:   |  :----:   |     :----:       
| NAME | Name of the station or area of the city where the data points were measured| String | nominal
| DATE | Date of measurement | String | interval
| TMAX | Maximum Temperature on the given date in Fahrenheit | int | ratio
|TMIN | Minimum Temperature on the given date in Fahrenheit | int | ratio
| SNOW | Inches of snow on a particular day | double | ratio
| PRCP | Inches of rain on a particular day | double | ratio


##### Crime Data Sets

|Variable Name | Description | Data Type | Measurement Type 
|    :----:    |    :----:   |  :----:   |     :----:       
| Incident_Number| A case report number | int | ordinal
|Offense_Type | A description of the type of crime committed, for example, burglary, assault, or homicide. | String | nominal
| Latitude | Latitudinal location of the crime | double | ratio
| Longitude | Longitudinal location of the crime | double | ratio
| Date | Date of the occurrence of the crime | String | interval


### Appendix 2: Reflections


### Appendix 3: Use of Envisioning Cards