Welcome to the NSC2017_hcvlab wiki!
# Welcome to the NSC2017_hcvlab wiki!

## 07/05/2017 

* Wrote a program with Jiyoung to find out the average waiting time and average time used to get food of people in the survival at certain minutes. 
* Created bar graphs to compare avg waiting time and num of people at the center. We discovered that time to get food is relatively constant for people coming at different times, even though num of people waiting varies. It is possible that people working in the center accelerate their speed when there is more people in the line to get food.
* Finished the poster 

## 06/30/2017
Jiyoung wrote the program to calculate number of people in the center  ( waiting/gettingfood) on MWF/TTH.

## 06/29/2017 --- ## 06/28/2017
* Made poster for the survival center: I tried to use clocks in different colors to represent time duration (each clock icon represents 10 min). However, this can be confusing to some people. Jordan suggested us to use more text to describe what is happening. 
* wrote programs to get the number of people present in every minutes: we want to show how many people are in the survival center at different time in a day. Our hypothesis is there will be more people when the center has just openned. If our hypothesis is correct, it would more reasonable telling people to come later in a day.


## 06/21/2017
I showed the interesting trend that I discovered yesterday to Jordan. We decided to make it a more readable graph for people who worked at the survival center. 
This afternoon we also discussed about the streaming data project. Jordan suggested we can do an experiment to track the eye movement of people when they look at streaming data. And we can also work on this year's vast challenge. 
The data of challenge one in vast challenge provide us information about the map of a park in the formatof image and data of what car and when did it pass by sensors in the park. To show cars moving in the park, we need to know the distance between each sensors. 

## 06/20/2017
I spent a few days creating the timeline in d3. Learning d3 was fun.
After talking to Jordan, we decided to build a more interactive version of timeline. Rather than showing times, we will have it showing duration. 
Lucy and I went on tableau and built a tornado chart with intake time as the middle line, time duration from arrival time to intake time on the left, and time duration from intake time to checkout time on the right. 
We discovered that for people who arrive before the opening time, there is an advantage spend less time from intake to checkout. 

## 06/08/2017
After completing my 800 rows in Mental Health project, I took sometime to take a look at the survival center data. By separating different ID into those without food stamps and with food stamps, I recounted number of people who come everyday. For people who do have food stamps, there is an obvious trend that more of them tend to come at the end of month. However, for people who don't have foodstamps, the number of people coming everyday generally don't have much fluctuations. This result validated what we suspected earlier.

## 05/31/2017
Today we finished the report. In the report, we summarized three main points.First, to explore the relationship between rain and how many people are coming, we need more data. Second, there are many interesting correlation between demographical factors. Third, more people tend to come at the end of the month, so if the survival center want to have less people coming together, it can definitely try to figure out why people tend to come later in the month.

> RJC: One possible reason why people tend to come at the end of the month is that [SNAP Benefits](http://www.mass.gov/eohhs/gov/departments/dta/food-assistance.html) are replenished at the BEGINNING of the month... this means that by the end of the month, many people's benefits have run out and so they come to the Survival Center to bridge the gap until the next month's benefits are loaded onto their card. We could test this hypothesis by looking to see if NSC patrons who receive SNAP benefits are more likely to come at the end of the month than those who do not receive SNAP benefits (or similarly, if people who come at the end of the month are more likely to be SNAP recipients than those who come earlier in the month).

## 05/30/2017
Goal of the week:
for this week, we will write a report about what we have already done last week (three bullet points) and continue to explore what are some significant correlations among variables in the data set. 
1.（DONE)Finding siginificant trends among different demographical features through chi square test
2.(DONE)Exploring the data through Tableau (the ultimate format will be a "story" including multiple sheets)
3.(STILL IN PROGRESS)Writing Report

Today, I spent most of time working on this project with Lucy. Through Chi-square analysis, we were able to discover some noticeable correlation between demographical features. We made visualization for each (approximately 10) of the significant relationships we have found on tableau.
For example, for people who don't speak English at home, they are much more likely to live in Northampton comparing to other places. Also, there is an increasing trend of people coming to the center each month. The number of people coming peaked at the end of the month. If the survival center hoped to reduce number of people coming in rush hours, it will be probably be good to have people coming on different days in a month. 
We are writing a report about what we have done on google doc and is about to finish it by tomorrow noon. 








## 05/25/2017
After discussing with Jordan, we decided to make some changes to the columns which have groups under-represented( such as "Languages","Location",and "Transportation"). For example, for languages, we altered languages other than English all as "Non-English", and therefore the factor can be used in the QDA. Also, through calculating the average number of people coming everyday, we added a column to specify whether less people are coming on that day or more people are coming.


## 05/25/2017 
We added `open_time`, `wait_open`, and `arrive_before_after` columns to the May dataset. `open_time` refers to the time that the survival center opened that day depending on the day of the week. `wait_open` refers to the waiting time in minutes, calculated by subtracting `open_time` from `time.arrived`. In the combined dataset, we calculated `income.per.person` by dividing `monthly.household.income` by `household_size`. We used that `income.per.person` to categorize the level of income into Low, LowMed, Med, MedHigh, and High, depending on the 20%, 40%, 60%, and 80% quartile of the values. We removed any pieces of data that seemed strange, such as Florence misspelled as Flonrece and a date value being in the `language.spoken.at.home` column. 
We have cleaned up all the data in May and April and upload it in R for qda test. Due to the limited data we have, the recent model only predicts about 48% of test conditions. Because almost all people use cars and speak English, the qda does not apply for "transportation" and "language". (Error message: Error in qda.default(x, grouping, ...) : rank deficiency in group 0) 
Some of concerns we have: 
1. Please rain more often. 
Only two days in May are rainy days. When we have more data of rainy days, we can do linear regression of #people come each day and how much they wait. (groups="rain","no_rain")
2. Ways to deal with the small groups of data. 
Even more data comes, this problem still cannot be solved. Maybe we need more data and analyze the data belong to these specific groups. (e.g only analyze the group of people who speak Spanish, Latino...)
3. More data& More data
The percentage of the prediction would probably increase if we have more data. 
So, dear Professor Crouser, when can we get all the data in May? :) 

## 05/24/2017
There were some rows of data in the May dataset that the values of `time.arrived` and `intake.time` were switched, so we fixed those specific rows with Excel. We divided the combined data file into two different data sets, one for April and the other for May. For April, we got rid of the two columns `time.arrived` and `time_waited_minutes` because those values were not given in the dataset. 
