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
* The problem situation is investigating how individual and government spending relates to life expectancy.
Some of the direct stakeholders in this situation are the general population, healthcare companies, and government
agencies that determine funding for healthcare. The background for this is the frequent policy discussions in US government on universal healthcare. Some of the ethics and tensions involved are that some groups would not want to pay increased taxes to fund universal healthcare, while other groups struggle to afford healthcare and believe it is a human right to have access to such resources. Some indirect stakeholders could be pharmaceutical companies or insurance companies that would lobby against
universal healthcare, and also the people affected by overpriced healthcare. Different countries around the world might see the
data and adjust new laws in their country to help their life expectancy go in the direction they want. The non-targeted use of
this data can be beneficial to countries around the world.


* The problem is that in the United States, a large portion of the population has to pay for access to healthcare,
whereas many other developed nations provide government-funded universal healthcare. The problem we are trying to
solve is to find out if the amount an individual has to spend is related to their general health and life expectancy, and additionally if the amount the government spends on the individual's healthcare affects their life expectancy.

* This problem matters because it is a highly debated topic in current U.S. politics, and could affect the health and wellness of millions of Americans depending on the policy decisions made. If there is actually a correlation between the amount a person has to spend on their own healthcare and their life expectancy, then this information can be used to help convince those in power to support universal healthcare.

* We will address the problem by comparing data on different sources of funding for individual healthcare across the world, and then compare the levels of spending to the life expectancy in those countries. That way we will be able to see if an individual has to spend more proportionally for their healthcare, does it actually affect their life expectancy. The results of our investigation can then be used to inform the public to help justify or nullify the demand for universal healthcare.

### 2.0 Research Questions  
Does government spending on healthcare per person in a country has a direct correlation with the life expectancy of that same country?
What are some patterns and relationships regarding life expectancy of different countries with the spending of those countries?  

### 3.0 The Data Sets  
All of our data came from the data sets at https://www.gapminder.org/data/. Gapminder is a Swedish company that created this data
set to fight the misconceptions about global development. They are known as a "fact tank" rather than a "think tank" as they have
all facts from countries around the world for the past several centuries. An observation in this data set would be considered as
a country, and with the data we're looking at it would be the life expectancy and individual or government spending in each of
these countries. Using our data could have some Value Tensions as information about certain countries around the world can be
brought up and controversy can start to form on how government spending is affecting the lives of their citizens. We can show
the correlation of life expectancy and government/individual spending using the data gathered from Gapminder. Crossing the
National Boundaries can be beneficial in some ways as countries can find ways to improve, but harmful at the same time because in
some countries around the world the government wants total control over the population and how to maintain it for their country.


When wrangling and cleaning up the data we chose to take an approach that aggregates
the data when possible. The idea is to think of each country as a key and the various attributes
about it as the values. Since each dataset spans a 15 year period, we averaged out                                   the values across that period for each country to get a more accurate and representative
perspective of the data. When taking these averages, missing values are removed, so that                             there is no accidental skewing of the data. Since our research question is mainly looking                            at what may have an effect on life expectancy, the data wrangling includes many                                      functions to join data by country and create plots with life expectancy as the                                       dependent variable. From the Data Dictionary, the Avg life expectancy variable                                       is the primary focus, and is compared with all other subsequent variables.     


### 4.0 Information Visualizations  
With each visualization we wanted to make the emphasis on examining how life
expectancy is dependent on certain variables. This is why life expectancy is
always plotted on the Y axis. We want to show that life expectancy is affected
by multiple factors, and can be increased with more health funding.
We also used ggplot2's smooth curve function to
make the distinction more clear to the viewer, especially since we have 2
continuous variables.

We also added a table containing all aggregated data, grouped by country. The user
can search for any value or country they want in the data, and change the ordering of the rows.
This allows the user to access and explore all the specific values included in the data.  

Our third visualization is a stacked barplot that allows the user to see the
differences in spending between any nations they select. This helps to show
how severely healthcare may be in some countries, or if citizens in a certain
country are paying way more for their healthcare than other countries. 

### 5.0 Technical description of Shiny application

In this shiny application, we split it into ui and server file. Data is read as csv files
and then wrangled using our analysis.R file. We used libraries like dplyr, tidyr, ggplot2, and shiny to 
build the application, plots, and data wrangling. The project is structured so that analysis code, data sources, and other various files are all in their respective directories. The ui and server files are in the root of the repo. We will try to determine if the correlation with our independent variables and life expectancy is statistically significant for this project. 

### 6.0 Conclusion
1. This project is able to take in 2 values that are very crucial in the field of healthcare, which are its cost and how effective the healthcare system which is show through life expectancy. This project is also did a good job at looking at private spending versus government spending and included data set throughout the world, not just the U.S. Its comprehensiveness is definitely one of the project's strength. However, the project still have weaknesses, the most important is that the dataset can only give us a correlation between spending and life expectancy rather than finding a cause-and-effect relationship between these two values.
2. So far the main lesson we learned is that there is a direct posstive correlation between spending, no what private or through the government, and life expectancy. Life expectancy is much higher is a country or individuals spend more for it. However, individuals spending seems to have lesser of an impact on increasing life expectancy than government spending.
3. This project has a lot of potential for more future research in the field of healthcare and government spendings. Future works can include deeper look into how healthcare spending is allocated or if there is other factor involved in correlation with life expectancy.
### 7.0 References
[1] By Yuasan - Own work, CC0,
https://commons.wikimedia.org/w/index.php?curid=32030396  
[2] World Bank, Health Expenditure and Financing - OECDstat 2017  
[3] Gapminder, https://www.gapminder.org/data/

Appendix
=======

### Appendix 1: Data Dictionary

| Variable Name | Description | Data Type | Measurement Type
| ------------- | ----------- | --------- | ----------------
| Avg life expectancy | An average of the life expectancy in each country between 1995 - 2010 | Derived | Continuous
| Private Share | The mean amount in USD paid by private parties for healthcare between 1995-2010, grouped by country | Derived | Continuous |
| Government Share | The mean amount in USD paid by the government for healthcare from 1995-2010, grouped by country | Derived | Continuous |
| Individual Spending | The mean amount in USD paid by individuals for healthcare from 1995-2010, grouped by country | Derived | Continuous |
| Gov Spending Ratio | The mean ratio of government healthcare spending to total spending from 1995-2010, grouped by country | Derived | Continuous
| Private Share | The mean percent of healthcare costs covered by private parties from 1995-2010, grouped by country | Derived | Continuous
| Has UHC | Denotes if a country has universal healthcare legislation or not | Observed | Ordinal  

### Appendix 2: Reflections
Shivaum: This project has been very beneficial to me and allowed me to learn a lot about translating a simple data set into a unique and fun Shiny app on the web. I also have been opened to this problem with life expectancy and government spending and it is helping me learn a lot about different countries around the world. Doing the simple assignments every week is a great way of building fundamentals and understanding R, but after doing an actual project it really helps to understand all aspects of the language and learning more about the use of R. When creating an application, a completely new perspective has to come to be able to complete such an abstract project and I am glad we were able to do this and given this opportunity to work on a such a cool project for class. I hope I am able to develop similar skills in future informatics classes and continue to develop as a coder and innovator.  

Khoi: The project so far have given me a lot of insights into the field of healthcare regarding how effective it is while comparing to the healthcare cost. Healthcare and its cost has been a hot topic in the country for the last few years with many contradicting opinions. This project has the potential of giving valuable information to guide that discussion. On the other hand, this project has allowed me to work on my coding skill more through R and being better at handling large data set to draw insightful conclusion.  

Colin: This project for me has been a great learning experience and I have gotten to explore advanced visualizations and data wrangling with a good degree of freedom in what I try. I hope that the results of this analysis can be useful to others looking at this subject, and that the visualizations provide good insights into the inequalities people face in this world in trying to get effective healthcare. Additionally, this project is a good learning experience for using git and working in a team. I've been able to learn through experience (and messing up a lot) how to fix and manage git repositories, and how to effectively leverage the branching and merging functions of git. 

### Appendix 3: Envisioning Cards
We were able to introduce our topic and relate to the Indirect Stakeholders and Non-targeted Use cards to display the affects of
the data we were looking at and how it can have a worldwide impact. In our data set explanation, we referenced the Value Tension and Crossing National Boundaries lines to explain how the correlation between our two observations can help all around the world and give new information about how successful different governments have been in the past.
