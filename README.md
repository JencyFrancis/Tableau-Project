**Seattle Airbnb Dashboard in Tableau**

This is a complete Tableau project using the Seattle Airbnb open dataset from Kaggle, which contains data from 2016. I imagined a client who wants to start an Airbnb business and needs to know where to buy, which size of home to choose and when the best time to rent it out is.

You can see the finished dashboard on [Tableau Public](add your Tableau Public link here).

**About the data**

The dataset has three tables, which I combined into one Excel workbook. The listings table covers about 3,600 homes, with location, property type, bedrooms, bathrooms and price. The calendar table holds the price and availability of each listing for each day. The reviews table contains the comments left by guests.

**What I did**

I connected the Excel workbook to Tableau and joined the tables. Tableau suggested joining on the ID columns, but that was wrong for the reviews table, because its ID is the review ID. I joined on listing ID instead.

The correct join produced about 23 million rows, which is above the 15 million row limit for Tableau Public. None of my charts used the reviews, so I removed that table from the final data source and lost nothing. After that I built five visualizations and combined them into one dashboard.

**The visualizations**

The first is a bar chart of average price by zip code, sorted from highest to lowest, with a color for each zip code. Next to it is a map of average price by zip code that uses the same colors as the bar chart, with labels on the map.

The third chart shows revenue by week, using the total price from the calendar table. I filtered out the few days of January 2017 because they made the chart drop off sharply at the end.

The last two charts focus on home size. One shows average price by number of bedrooms, where I converted bedrooms to a dimension and removed null and zero values. The other shows the number of listings by bedrooms, using a distinct count of listings, which shows how much competition there is for each home size.

**What the dashboard shows**

The most expensive zip code was 98134, with an average price of about $206 per night. Demand is lowest from early January to February and highest in the summer and around the holidays at the end of the year.

Price goes up as the number of bedrooms goes up, while competition goes down. There are about 1,800 listings with one bedroom, but only about 20 with five bedrooms.

**Skills used**

Excel data source, table joins, calculated averages and distinct counts, converting measures to dimensions, filters, time series, maps and dashboard layout.

**Notes**

The data is from 2016, so it is not current. Airbnb publishes newer data every month, which would be a good way to extend this project. There are also many columns I did not use, such as weekly and monthly prices, cleaning fees and review scores.
