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

We did this by obtaining weather and crime datasets for the five cities we chose. We then filtered them to only include the data from January 1st, 2018 to December 31st, 2018. We standardized all the data sets to contain the same five variables: type of offense, date, latitude, longitude, and incident number.

Our first set of visualizations contains maps of the five cities in question. The user can then select the weather or max temperature and the system will choose a day that matches that description and display the crime distribution on that day. 

This data could be useful to a plethora of people from civilians who can use it to be more mindful of crime patterns in their area as well as law enforcement who can use it to potentially develop more refined predictive models.

### 2.0 Research Questions

* What type of weather, if any, deters crime from happening?  
  * Does heavy precipitation deter crime from happening?
  * At what temperature does crime rise and fall?
* Are certain types of crimes more likely to occur in particular weather patterns?
  * Are there higher rates of robberies on days with higher temperatures?


### 3.0 Possible Data Sets

#### Weather Data Sets  

* The [data sets](datasets/Weather_Data.csv) that we will be using to study this are from the NOAA that outline precipitation, maximum and minimum temperature, snowfall, and other weather conditions over a period of one year in Seattle. 15 attributes, thousands of observations. The data came prefiltered for the given year that we wanted to study but we had to further filter it to omit missing temperature observations or observations of suburbs and surroundings areas of cities that we didn't want to focus on. 

* Strengths/Weaknesses : The NOAA data sets were strong in that all five cities came from the same source and therefore were easily comparable since they had the same variables and points and units of measurement. There was a lot of redundant or missing data that had to be cut out and information was limited to particular stations where the weather is measured from and doesn't always represent the city as a whole. 
  
#### Crime Data Sets  

* The second data sets that we will be using outline crime reports from five major cities: [Seattle](https://data.seattle.gov/Public-Safety/Crime-Data/4fs7-3vj5), [Boston](https://data.boston.gov/dataset/crime-incident-reports-august-2015-to-date-source-new-system/resource/12cb3883-56f5-47de-afa5-3b1cf61b257b), [Denver](https://www.denvergov.org/opendata/dataset/city-and-county-of-denver-crime), [Chicago](https://data.cityofchicago.org/Public-Safety/Crimes-2001-to-present/ijzp-q8t2), and [Austin](https://data.austintexas.gov/Public-Safety/Crime-Reports-2018/vmn9-3bvu). 

##### Seattle's Data 
* The second data set that we will be using is from the Seattle Police Department (published on the City of Seattle’s data portal) that documents the crimes reported within the city. We will use the data collected over one year. The data set was created to inform the public and to display the crime statistics that are happening within the Seattle area. The data set includes variables that list the report number, type of crime, the time it occurred, reported time and the area in which the crime occurred. The reports do not mention anything about race or age of the suspect or the person filing the report.

* Strengths/Weaknesses: This dataset had most of the data we were hoping to collect, except for the latitude and longitude columns that were included in all the other data sets. This data set did have a neighborhood column, but it didn’t specify where exactly in the city these crimes occurred. The Seattle government’s website to our knowledge had not disclosed why they didn’t record these points in the data set, but it could be for safety and precautionary measures-- which, if that may be the case, is a different perspective than other cities we are analyzing. The envisioning card that directs the lack of a specific location is the ‘Non-Targeted Use’ card. The card discusses how systems might fall into the wrong hands, and that data could be used to target specific areas of crime, such as neighborhoods or buildings. 

##### Boston's Data
* The crime data set we collected for this city is from the Boston Police Department (BPD). The data comes directly from them and dates from 2015 to 2019. It was created to inform the public about the type of crime that occurs in the city and it serves as a log to track the city’s health and wellness as a community. As safety and crime are linked, individuals can use that data to learn and explore things as we please. The variables (columns) listed in each observation were the incident number, the location, date, time, occurrence, street, coordinates, type of offense and shooting deaths. Similar to the Seattle data set, race, age, and the type of individual who reported this crime was not added to the report statistics.

* Strengths/Weaknesses: In the raw dataset, the variables collected and filed for each report were very specific in addressing when, where, and the type of crime that was committed. It was extremely specific in location and it had several columns to specify the dates that the reports were categorized. However, I think that reporting the zip codes or neighborhoods would have been more useful, rather than just street names. This would affect how visualizations could be made and it could help determine more conclusions about crime activity in the neighborhoods of the city. Another strength of the dataset is it’s the accessibility to the public, as it was published by the government of Boston. The accessibility of this data set connects to the ‘Indirect Stakeholders’ envisioning card, as the database exists to inform citizens about the community they live in. And while all citizens aren’t recorded in the crime database, many of the community members are affected by the data that is shared.

##### Denver's Data 
* For Denver’s second data set, we will be using a dataset from Denver’s city government website that has an open data catalog with information regarding Denver’s logistical happenings. The data set includes variables that record the date and time of the crime, the type of crime, the larger category of crimes under which it falls, whether or not it was officially charged as a crime, and where it happened. The reports contain no information about the suspect or the person who reported the crime. The Denver data set also takes certain measures to omit information in accordance with legal restrictions. Crimes, where juveniles were the victims, suspects, or witnesses, have been removed as well as any reports of sexual assault. 

* Strengths/Weaknesses: Like previous examples, a strength of the dataset was it’s accessibility to the public, with the intention of being as informative as possible. The dataset did have a disclaimer, describing that cases regarding youth (juveniles) and child abuse were omitted for privacy reasons. The omittance children crime data from the data set relates to the ‘Consider Children’ envisioning card, in that it raises the question of how systems affect the development of children morally and socially. Nationally, many crime reports and statistics avoid including crimes revolving children. The data also claimed that crimes that do not have accurate or specific locations to be mapped were omitted from the dataset. One thing this dataset has but others did not, was the zip code column. 

##### Chicago's Data
* The data we are using is from the Chicago Data Portal. It was created in order to inform the public and to be transparent about the safety of the city. The variables in the data set include the crime type, time of occurrence, location, date, primary type, and description. The data set does not specify the age, race, or any information about who reported the data or the suspect(s) affiliated with the report.

* Strengths/Weaknesses: I think a weakness to this dataset, was the fact that it was so large, it was hard to parse manually, from another user’s perspective. Since the data log goes back to the year 2001, the number of reports that have been filed can be overwhelming to each user, especially with a lot of columns that may not mean a lot to them. On the other hand, the large data aggregation of the police report makes it easier for people to analyze trends over time in this specific city/ area. Given that this dataset was the longest record of data we encountered, the amount of information it aimed to provide can be seen as a strength. Considering the ‘Choose Desired Values’ envisioning card, we can assume that this large amount of data is given to the public for many reasons. Not only to facilitate the discussion of transparency in the Chicago community but for individuals who hope to study the city in the context that would rely on that data. 

##### Austin's Data
* Austin’s second dataset is from the official City of Austin data portal that contains many public data sets about the city from infrastructure to safety. This data set contains multiple variables regarding the time of the crime, the data, location, type of crime, and other administrative data such as incident ID. The report, much like the other data sets, contains no record of the person who reported the crime nor the suspect(s).

* Strengths/Weaknesses: This dataset had a lot of similarities with our previous datasets. They also included a zipcode that could help individuals map and analyze certain neighborhoods for crime. What was unique about this dataset, was that they decided to categorize the type of crime as ‘Highest Offense,’ presumably the highest offense someone could be charged for the crime. Other than that, we found that this data set didn’t have weaknesses or strengths that were too particular. 

##### Data Wrangling 
* Each individual data set was extremely large and had to be filtered down to a subset. We used the 'dplyr' and 'tidyr' packages to select the columns we decided were relevant to our study. In this case, the columns we decided to analyze are the **ID, Date, Offense Type, Latitude,** and **Longitude** columns of the datasets. 

* The data sets were also filtered to include only information from 2018. Additionally, columns were filtered and renamed so as to maintain a standard across all five data sets. As each dataset varied in the information that they provided, we selected columns that had the most similar data types and renamed them for consistency. Each data set varied in length when first downloaded depending on the range of its data, for example, the Denver data set was reduced from about 500,000 rows down to about 69,000. Data points with missing information were omitted. 

* Lastly, we formatted the 'Date' columns to remain consistent with the weather datasets and for our SHINY application. 

### 4.0 Information Visualizations

![](https://scx2.b-cdn.net/gfx/news/2018/2-violentcrime.jpg) 


Figure 1: Typical two-dimensional graph with two lines. One represents the crime rate over time, the other represents the weather for that particular day measured in temperature, precipitation, etc.(Source: Harp)

![](https://ggwash.org/images/posts/200806-seattlewalkscore.png)

Figure 2: Heat maps of Seattle demonstrating the crime rate on a particular day with a particular weather pattern. The heat map changes as new weather types are selected. (Source: GGWASH)


### 5.0 Technical Description of the Shiny Application

Seen in our ‘data_handling.R’ file, we use the dplyr, tidyr, ggplot2, and leaflet packages to manipulate our data. The first major component of our code shows how the raw data of the weather .csv files are loaded into R and how we retrieve information from them. Because we wanted to analyze the crime rates during specific weather conditions, the initial function (weather_data) is able to retrieve certain dates of specific weather conditions and return them as a string. These dates are important, as we move into the second portion of our code. The second portion of our code returns a leaflet map (crimemap) that plots the types of crimes on a city map, plotting the latitude and longitude coordinates. The temp_plot function then combines the dates and the crime mappings into a plot that shows the crime and weather type over the course of a one year period. We can then use this information (and adjust the inputs) to compare the visualizations between different cities and the seasonal weather patterns. The last portion of our code shows how we aggregated the data for each data set, loaded the raw data via .csv files, and how we rewrote the new data frames to be consistent with each other (formatting the ‘Date’ column and renaming them to fit our mapping functions). 

### 6.0 Conclusion

Studying the impacts of weather on crime is an unimaginably broad scope that we had to narrow down greatly. This was our project’s biggest weakness. Narrowing scope is difficult and in doing so we lose the ability to generalize our learning to many parts of the country — but, it’s a start. On the other hand, the data sets for the cities that we did choose were very informative and contained a lot of the data that we needed to visualize not only timing but also location of various crimes. Another strength of our project was that we were able to make our data sets look similar enough to compare the visualizations from various cities to each other with minimal statistical disparity.

Even at the midway point, this project has taught us a lot. We had to figure out how not only to collect data but to clean it up to have to function for our purposes. This ended up being one of the more challenging things because our data sets came from different sources so not only did we have to filter them, but also standardize them. This data had to then be aggregated for the next step of creating visualizations.

Like previously mentioned, this study is not comprehensive but opens up further avenues for research. For example, this data set can now be expanded to different areas of the country, looking at smaller towns and country side where city layouts and densities are different. Additionally, one could look more carefully into specific days and see weather crime rates spike depending on time of day as well as weather which fluctuates throughout the day. 

---

### References

[1] Ryan D. Harp et al, The Influence of Interannual Climate Variability on Regional Violent Crime Rates in the United States, GeoHealth (2018). https://phys.org/news/2018-11-violent-crime-warmer-winters.html.

[2] Alpert, David. “WalkScore Heat Maps.” Greater Greater Washington, 13 June 2008, https://ggwash.org/view/498/walkscore-heat-maps.

Crime Reports in Seattle per day - [Dataset](https://data.seattle.gov/Public-Safety/Crime-Data/4fs7-3vj5)

Crime Reports in Boston - [Dataset](https://data.boston.gov/dataset/crime-incident-reports-august-2015-to-date-source-new-system/resource/12cb3883-56f5-47de-afa5-3b1cf61b257b)

Crime Reports in Denver - [Dataset](https://www.denvergov.org/opendata/dataset/city-and-county-of-denver-crime)

Crime Reports in Chicago - [Dataset](https://data.cityofchicago.org/Public-Safety/Crimes-2001-to-present/ijzp-q8t2)

Crime Reports in Austin - [Dataset](https://data.austintexas.gov/Public-Safety/Crime-Reports-2018/vmn9-3bvu)


Weather Statistics Per Day - [Dataset](datasets/Weather_Data.csv)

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
| AWND | Measures the wind speed on a particular day | double | ratio


##### Crime Data Sets

|Variable Name | Description | Data Type | Measurement Type 
|    :----:    |    :----:   |  :----:   |     :----:       
| Incident_Number| A case report number | int | ordinal
|Offense_Type | A description of the type of crime committed, for example, burglary, assault, or homicide. | String | nominal
| Latitude | Latitudinal location of the crime | double | ratio
| Longitude | Longitudinal location of the crime | double | ratio
| Date | Date of the occurrence of the crime | String | interval


### Appendix 2: Reflections

**Allessandra** 

So far in this project, I have learned that creating data visualizations with R is not as hard as I initially thought. The only part that has been the hardest part so far, has been the data aggregation and in R from the raw data sets that we originally downloaded. Once we learned how to push the data up to Github and once we renamed our columns to use the same variable names, it was much easier to work with data by writing the one function that all the data sets (crime) could be computed in. This project has stretched my identity, and I find myself identifying as a coder and innovator, whereas in other projects I have mostly been a leader or designer. This project has taught me what problem-solving processes developers and coders undergo in tackling an ambiguous problem to solve. In the future, I would love to explore more cities around the United States and to compare that by region and/or state. But, given the time constraint and our abilities, I am excited to see what our 5 data sets reveal. 

**Bradley**

In this project I have been working on the shiny app and developing visualizations for the project. The hardest part is learning as I go, and developing new ways to visualize data. Shiny can be difficult to understand without prior knowledge, but it became more simple as I worked on it more and more. Going forward, I want to improve the look of the visualizations and make sure they are fully functional. Working within a team on a coding project is a new experience, but I am definitely ready for the challenge. We have worked well and divided up the work efficiently and I feel comfortable with how this project is going.

**Ash**

This project was challenging in its own way. Despite working in the same location, we ran into some merge conflicts and other technical difficulties along the way. This was frustrating since when I first started I imagined the coding or designing itself to be the hardest part but I had to confront and learn that everywhere from the individual parts to putting them all together is all part of this type of project. Additionally, this project forced me to think a little more creatively about how I solve problems since one single line of code affects more than just output to a console and has a larger impact on the overall project. I was working primarily on cleaning up the datasets to then use in the visualizations.

Next time, I would start a little earlier to avoid last-minute rushes and maybe start by mapping out a plan as opposed to figuring it out as we go. Overall, this assignment did well in having us work a little more cohesively since each subsequent section only worked if the last part was functional and that comes from learning to work together. 


### Appendix 3: Use of Envisioning Cards
For this project, we have employed the use of the following cards: **Non-Targeted Use, Consider Children, Choose Desired Values,** and **Indirect Stakeholders**. We used these cards to think about which columns we wanted to analyze and how they were the most relevant information to include in our project. Using the cards helped us determine the goal of our project (what information we wanted to provide) and it also helped us reflect on how the information could be skewed negatively. We made sure to include only information that was necessary and information that was the most informative in the context of our problem statement(s). The use of envisioning cards also helped our group understand why our data sets were constructed with the data they represented and which information was omitted.  
