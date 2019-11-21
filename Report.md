# Correlation between Health Spending and Life Expectancy
### Project Life
#### Khoi Khong (khoik@uw.edu), Colin Kwiecinksi (colinkwi@uw.edu), Shivaum Kumar (kumars7@uw.edu)

Info-201: Technical Foundations of Informatics  
=======
## Technical Report
#### Khoi Khong, Colin Kwiecinski, Shivaum Kumar  

INFO-201: Technical Foundations of Informatics  
The Information School  
University of Washington  
Autumn 2019  

### 1.0 Introduction  


### 2.0 Research Questions  
Does government spending on healthcare per person in a country has a direct correlation with the life expectancy of that same country?
What are some patterns and relationships regarding life expectancy of different countries with the spending of those countries?  

### 3.0 The Data Sets  
All of our data came from the data sets at https://www.gapminder.org/data/. Gapminder is a Swedish company that created this data set to fight the misconceptions about global development. They are known as a "fact tank" rather than a "think tank" as they have all facts from countries around the world for the past several centuries. An observation in this data set would be considered as a country, and with the data we're looking at it would be the life expectancy and government spending in each of these countries. (mention envisioning cards)


### 4.0 Information Visualizations  
With each visualization we wanted to make the emphasis on examining how life
expectancy is dependent on certain variables. This is why life expectancy is
always plotted on the Y axis. We want to show that life expectancy is affected
by multiple factors, and can be increased with more health funding.
We also used ggplot2's smooth curve function to
make the distinction more clear to the viewer, especially since we have 2
continuous variables.

### 5.0 Technical description of Shiny application


### 6.0 Conclusion

### 7.0 References
[1] By Yuasan - Own work, CC0,
https://commons.wikimedia.org/w/index.php?curid=32030396  
[2] World Bank, Health Expenditure and Financing - OECDstat 2017  
=======

### Appendix 1: Data Dictionary

| Variable Name | Description | Data Type | Measurement Type
| ------------- | ----------- | --------- | ----------------
| Avg life expectancy | An average of the life expectancy in each country between 1995 - 2010 | Derived | Continuous
| Private Share | The mean amount in USD paid by private parties for healthcare between 1995-2010, grouped by country | Derived | Continuous |
| Government Share | The mean amount in USD paid by the government for healthcare from 1995-2010, grouped by country | Derived | Continuous |
| Individual Spending | The mean amount in USD paid by individuals for healthcare from 1995-2010, grouped by country | Derived | Continuous |
| Gov Spending Ratio | The mean ratio of government healthcare spending to total spending from 1995-2010, grouped by country | Derived | Continuous
| Gov Share | The mean percent of healthcare costs covered by the government from 1995-2010, grouped by country | Derived | Continuous
| Private Share | The mean percent of healthcare costs covered by private parties from 1995-2010, grouped by country | Derived | Continuous



### Appendix 2: Reflections


### Appendix 3: Envisioning Cards
>>>>>>> 738843f9c5f96c62ceb9d8fefd783c0f45dbc818
