# Hotel Booking Analysis: Understanding Cancellations, Pricing and Demand

This is an exploratory data analysis project on hotel booking data from a City Hotel and a Resort Hotel in Portugal. I wanted to find out why so many bookings get canceled, what drives room prices, and when the hotels are busiest, so they can plan staff, pricing and deposit rules better.

## Dataset

The data is the Hotel Booking Demand dataset from Kaggle. It has 119,390 bookings and 32 columns, covering arrivals from July 2015 to August 2017.

## Tools Used

* Python
* Pandas and NumPy
* Matplotlib and Seaborn
* Statsmodels

## Data Cleaning

* Filled the 4 missing values in children with 0
* Filled missing country with "Unknown"
* Missing agent and company mean the booking was made without one, so I labelled them "No Agent" and "No Company" and added has_agent and has_company columns
* Replaced the meal value "Undefined" with "SC" since both mean no meal package
* Fixed two wrong ADR values (one negative and one of 5400) using the median ADR of the same hotel and month
* Converted the arrival and reservation dates to proper date format
* Added total_nights and total_guests columns
* Kept the 31,994 duplicate rows and only flagged them, because there is no booking ID and many of them are real group bookings. Removing them would drop the cancellation rate from 37% to 27%

## Questions Answered

The project answers 25 questions split into three levels.

**Basic:** lead time, bookings by hotel, cancellations, busiest month, special requests, top countries, ADR by hotel, parking, stay length and travel agent bookings.

**Medium:** cancellation rate by hotel, ADR by market segment, lead time and cancellations, distribution channels, previous cancellations, ADR trend over the years, revenue by month, special requests and ADR, repeated vs new guests and room types.

**Advanced:** a logistic regression to find what affects cancellations, a linear regression of ADR on adults, children and babies, booking changes and special requests, seasonal cancellations and lead time by market segment.

## Key Findings

* 37% of all bookings were canceled. City Hotel cancels far more often (41.7%) than Resort Hotel (27.8%)
* Past cancellations are the strongest sign that a guest will cancel again. Each past cancellation raises the odds of canceling about 18 times
* Bookings made far ahead are risky. Only 19% of bookings made within 30 days were canceled, against 68% of those made over a year ahead
* Guests who make special requests or have stayed before cancel much less
* August is the busiest and highest earning month, and January is the quietest
* 86% of bookings come through travel agents, and Portugal is the biggest market followed by the UK, France and Spain
* Average ADR rose every year, from 87 in 2015 to 115 in 2017

## Recommendations

* Ask for a deposit on bookings made a long time in advance
* Keep a close watch on guests with a history of cancellations
* Plan staff and pricing around the summer peak and run offers in the winter months
* Encourage direct bookings to save on agent commission

## How to Run

1. Download hotel_bookings.csv from Kaggle and put it in the same folder as the notebook
2. Install the libraries

```
pip install pandas numpy matplotlib seaborn statsmodels
```

3. Change the file path in the first code cell to your own path and run all cells
