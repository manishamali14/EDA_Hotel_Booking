# Hotel Booking Analysis: Understanding Cancellations, Pricing and Demand

## About the Project

This project was done as part of my data analytics training at Jobaaj. The goal was to explore a real hotel booking dataset and find patterns that can help hotels run better. I looked at why guests cancel, what affects the room price, which months are busiest and where the bookings come from. At the end I have shared some recommendations based on what I found.

I used the Hotel Booking Demand dataset from Kaggle. It has 119,390 bookings and 32 columns for two hotels in Portugal, a City Hotel and a Resort Hotel, with arrivals from July 2015 to August 2017.

## Project Requirements

The project asked me to:

* Load the dataset and clean it properly before analysis
* Handle missing values, wrong values and duplicates
* Answer 25 questions split into Basic, Medium and Advanced levels
* Use charts to show the results
* Use regression to find what affects cancellations and room prices
* Write insights for every question and give business recommendations

## Tools and Technologies

* Python
* Jupyter Notebook on Kaggle
* Pandas and NumPy for cleaning and analysis
* Matplotlib and Seaborn for charts
* Statsmodels for logistic and linear regression

## Process

**1. Understanding the data**

First I checked the shape, column types, missing values and duplicates. I found missing values in children, country, agent and company, and 31,994 duplicate rows.

**2. Data cleaning**

* Filled the 4 missing values in children with 0
* Filled missing country with "Unknown"
* A missing agent or company means the booking was made without one, so I labelled them "No Agent" and "No Company" and also made has_agent and has_company columns
* Changed the meal value "Undefined" to "SC" because both mean no meal package
* Found two wrong ADR values, one negative and one of 5400, and replaced them with the median ADR of the same hotel and month
* Converted the arrival date and reservation status date into proper dates
* Created new columns like total_nights and total_guests

At first I dropped the duplicates, but then I noticed the cancellation rate changed a lot, from 37% to 27%, so I went back and kept them. The dataset has no booking ID, so many of these rows are real separate bookings, like a group booking several same rooms.

**3. Exploratory analysis**

I answered the Basic and Medium questions using groupby, value counts, averages and correlation, and made a chart for each one.

**4. Statistical analysis**

For the Advanced questions I used a logistic regression to find which factors affect cancellations, and a linear regression to see how the number of adults, children and babies changes the ADR. I also compared cancellations across months and seasons and looked at lead time for each market segment.

## Insights

* 37% of all bookings were canceled, so more than 1 in 3 bookings never turned into a stay
* City Hotel gets about twice as many bookings as Resort Hotel but also cancels a lot more (41.7% compared to 27.8%)
* Each past cancellation raises the odds of canceling again about 18 times
* Only 19% of bookings made within 30 days were canceled, but 68% of bookings made more than a year ahead were canceled
* August is the busiest month and brings in the most revenue, while January is the quietest
* 86% of bookings came through travel agents
* The average daily rate went up every year, from 87 in 2015 to 115 in 2017

The finding that surprised me the most was how strongly past cancellations predict a new cancellation. I expected lead time to matter the most, but previous cancellations were far ahead of everything else.

## Recommendations

* Ask for a deposit or use a stricter cancellation policy for bookings made far in advance
* Keep track of guests who have canceled before and ask them for a deposit
* City Hotel should be more careful with overbooking and deposit rules since it cancels the most
* Plan more staff and higher prices for the summer months and give special offers in winter to fill rooms
* Try to get more direct bookings through the hotel website to save on agent commission
* Start a loyalty program to bring back repeated guests and encourage longer stays

## What I Learned

This project helped me practise real data cleaning, especially deciding when to fill missing values and when not to delete data. I also learned how to read odds ratios from a logistic regression and how to turn numbers into simple business suggestions.

## Author

**Manisha Mali**

* LinkedIn: [Manisha Mali](https://www.linkedin.com/in/manisha-mali-970b44129)

If you have any feedback or suggestions about this project, feel free to reach out to me. Thank you for reading!
