Welcome to the misc wiki!

This repository contains some ad hoc scripts written on an as-you-go basis. 

# Prime number finder 
The scripts "prime_n.py" and "prime_n.R" identify and print the first n prime numbers. These scripts are optimised to reduce the number of trials. The running time is also printed in both codes to compare the execution of codes in Python vs R. 

# Term structure optimiser
The script "term_optimise.R" aims to track and replicate a target series defined in the last column of ["term_quotes.csv"](https://github.com/hkalager/misc/blob/main/term_quotes.csv). The csv file contains six columns: 
* "date_missing" the monthly time series accompanying the missing values to be constructed (second column); 
* "price_build": the price series to be completed with the first two observations provided matching the dates in the first column; 
* "quarter block" quarterly time series for which market prices are already observed (fourth column); 
* "mean_Q" quarterly averages for observed values; 
* "date_base": the monthly time series accompanying the target series (sixth column); 
* "Reference curve": the target price series provided as actual forward agreements.

The goal is to track the target series (green line in the figure below) from the starting points started in the csv file. This tracking must satisfy the market conditions (i.e. match the quarterly averages as close as possible) which having maximum correlation relative to the target series.
Two tracker series are introduced given the starting point (the first two observations in the [csv file](https://github.com/hkalager/misc/blob/main/term_quotes.csv)). The base tracker series (blue line) co-moves with the green series.

![term_structure](https://user-images.githubusercontent.com/85748589/157899689-8507c315-4dfc-48d6-823b-9c16e8f1fc72.png)
 