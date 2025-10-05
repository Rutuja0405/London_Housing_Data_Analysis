London Housing Data Analysis Project                                                                

    Overview

This project focuses on analyzing the London housing market data using Python and Pandas.
The dataset contains historical data on:
* Monthly average house prices
* Yearly number of houses sold
* Monthly number of crimes committed

The purpose of this project is to clean, manipulate, and analyze the dataset to discover patterns and gain insights about the housing market and crime rates in different areas of London over time.
This project is beginner-friendly and helps in understanding how to work with time-series data, extract useful information, and perform essential data analysis tasks step-by-step.           
    
    Objectives

The main objectives of this project are to:
* Understand and explore the dataset by loading and viewing it in Pandas.
* Convert and manipulate date-time columns for time-based analysis.
* Add, remove, and modify columns to make the dataset more meaningful.
* Identify patterns and insights related to housing prices and crime statistics.
* Practice filtering, sorting, and grouping data to answer real-world questions.


      Questions Solved

This project answers the following step-by-step questions:
1) Convert the Datatype of Date column to Date-Time format.

2) Create New Columns:
* (2.A) Add a new column year that contains only the year.
* (2.B) Add a new column month as the second column that contains only the month.

3) Remove the year and month columns from the dataframe.

4) Filter and Count:
* Show all records where No. of Crimes is 0.
* Count how many such records exist.

5) Find yearly statistics for average_price in England:
* Maximum average price per year
* Minimum average price per year

6) Find the area-wise statistics for crimes:
* Maximum number of crimes per area
* Minimum number of crimes per area
  
7) Filter average price:
* Show the total count of records for each area where the average price is less than 100,000.