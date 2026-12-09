# Seattle Airbnb Dashboard in Tableau

This is a complete Tableau project using the Seattle Airbnb open dataset from Kaggle (data from 2016). I imagined a client who wants to start an Airbnb business and needs to know where to buy, which size of home to choose, and when the best time to rent it out is.

**Dashboard link:** add your Tableau Public link here

## About the data

The dataset has three tables, which I combined into one Excel workbook:

* **Listings** has about 3,600 homes, with location, property type, bedrooms, bathrooms, and price
* **Calendar** has the price and availability of each listing for each day
* **Reviews** has the comments left by guests

## What I did

1. Connected the Excel workbook to Tableau and joined the tables. Tableau suggested joining on the ID columns, but that was wrong for the reviews table, because its ID is the review ID. I joined on listing ID instead.
2. Removed the reviews table from the final data source. The correct join produced about 23 million rows, which is above the 15 million row limit for Tableau Public. None of my charts used reviews, so nothing was lost.
3. Built five visualizations and combined them into one dashboard.

## The visualizations

* **Average price by zip code.** A bar chart sorted from highest to lowest, with a color for each zip code.
* **Map of average price by zip code.** It uses the same colors as the bar chart, with labels on the map.
* **Revenue by week.** A time series of the total price from the calendar table. I filtered out the few days of January 2017 because they made the chart drop off sharply at the end.
* **Average price by number of bedrooms.** I converted bedrooms to a dimension and removed null and zero values.
* **Number of listings by bedrooms.** A distinct count of listings, which shows how much competition there is for each home size.

## What the dashboard shows

* The most expensive zip code was 98134, with an average price of about $206 per night.
* Demand is lowest from early January to February. It is highest in the summer and around the holidays at the end of the year.
* Price goes up as the number of bedrooms goes up.
* Competition goes down as the number of bedrooms goes up. There are about 1,800 listings with one bedroom, but only about 20 with five bedrooms.

## Skills used

Excel data source, table joins, calculated averages and distinct counts, converting measures to dimensions, filters, time series, maps, and dashboard layout.

## Notes

The data is from 2016, so it is not current. Airbnb publishes newer data every month, which would be a good way to extend this project. There are also many columns I did not use, such as weekly and monthly prices, cleaning fees, and review scores.
