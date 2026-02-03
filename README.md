#
# ANALYSIS OF AIRCRAFT RISK FOR NEW AVIATION DIVISION
# 
# Author:Joy Wambui Nyuguto
# Project:Phase 1 Project
# 


# ## Business Understanding
# Our company is expanding in to new industries to diversify its portfolio. Specifically, we are interested in purchasing and operating airplanes for commercial and private enterprises.
# I am charged with determining which aircraft are the lowest risk for the company to start this new business endeavor and translate my findings into actionable insights that the head of the new aviation division can use to help decide which aircraft to purchase.


# ## Data Understanding
# ### The  data set *flight.csv*,which is a csv file,has been obtained from the *Aviation Crashed Flights Data* sourced from Kaggle.
# ### The data set contains information  information about aviation accidents scraped from the Aviation Safety Network (ASN) uncluding Date of the crash,aircraft type,Aircraft registration code,Operator,Number of fatalities,Location of the crash and damage severity.
# 


#Importing Libraries 
   #import pandas as pd
   #import numpy as np
   #import matplotlib.pyplot as plt


#Loading the Data


#  DATA PREPARATION
 ## 1.Renaming Columns
 ## 2. Dropping Unecessary Columns
 ## 3.Checking for Duplicates.
 ## 4.Handling Missing Values
 ## 5.Parsing Dates


# # DATA ANALYSIS & VISUALIZATION

# ## 1.Top 10 Aircrafts type by Number of Accidents
!
 ## 2.Top 10 Aircrafts by total number of Fatalities

 ## 3.Top 10 Aircrafts by average Fatalities

## 4. Distribution of Damage Severity across Accident incidences

## 5.Damage Severity by Aircraft Type

## 6.Top 10 Aircrafts with low damage severity(non/Minor)

## 7.Top 10 Aircrafts with highest damage severity(Write_offs)

## 8.Number of aircraft accidents per year


# ### INSIGHTS

# ### Insight 1
# From the visualizations 1.'Top 10 Aircrafts type by 'Number of Accidents' and 2.'Top 10 Aircrafts by number of Fatalities' it is evident that the aircraft type *Cessna 208 Grand Caravan* , has the highest count in number of accidents however they have low average and low total number of fatalities per incidence.

# ### Insight 2.
# From the visualizations 1.'Top 10 Aircrafts type by 'Number of Accidents' and 2.'Top 10 Aircrafts by number of Fatalities', it is evident that the aircraft type *Boeing 737*, have  low accident occurrence counts however they have higher average and higher total number of fatalities per incidence.

# ### Insight 3

# From the visualization 4.'Distribution of Damage Severity across Accident incidences' ,a higher percentage of accidents(more than 600)  result in substantial damage and only a small portion of accidents cause w/o(Total Loss) or non (No Damage / Minor) damage

# ### Insight 4

# From the visualization 7'Top 10 Aircrafts with highest damage severity(Write_offs)',it is evident  that aircrafts type *Cessna 208 Grand Caravan* have the highest damage severity as they have the highest write-offs compared to other aircrafts 


# ### Insight 5

# From the visualization 6.'Top 10 Aircrafts with low damage severity(non/Minor)' it is evident that the  aircrafts type *Boeing 737* low damage severity compared to others.

# ### Insight 6

# From the visualization 8.'Number of aircraft accidents per year', it is evident that the number of accidents  were reducing between the year 2018-2022 but there was a slight increase in the year 2022


# # RECOMMENDATIONS


# ### Recommendation 1


# Purchase Boeing 737 for commercial passangers purposes-These aircrafts have low counts in number of accident occurrences and low damage severity(non/minor) ,therefore making them suitable for high number of travels due to low safety and financial risk.

# ### Recommendation 2

# Purchase  *Cessna 208 Grand Caravan* for private or low number of passanger travels as  they have low average and total number of fatalities per incidence,making it suitable  when the priority is survivability of passangers rather than incidences.This is a low-risk choice for private travels.


# ### Recommendation 3


# Avoid purchasing certain aircrafts types including models of  Antonov and Beechcraft as they have both  high damage severity(Write_offs) and record high fatality rates during accident occurrences


# # NEXT STEPS

# - Expand analysis with additional recent data (2024-2025) before making final decisions
# - Perform a full cost-benefit analysis on the recommended aircrafts including purchase costs,maintainance costs,projected profitsor losses ,insurance etc.
# - Conduct training programs on how to maintain aircrafts to avoid future risks. 


# Exporting the cleaned data to be usedd in Tableau


## df.to_csv("cleaned_aviation_data.csv", index=False)



Aircraft Risk Analysis Dashboard in Tableau
https://public.tableau.com/app/profile/joy.wambui/viz/AircraftRiskAnalysisDashboard_17701092242740/Dashboard1




