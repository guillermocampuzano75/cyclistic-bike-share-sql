# cyclistic-bike-share-sql:
How do Casual Riders use Cyclistic bikes differently from Member Riders?

**Author:** Guillermo Campuzano
**Tools Used:** Google BigQuery (SQL), Microsoft Excel
**SQL Scripts for Analysis:** [avg&total.sql](https://github.com/user-attachments/files/35628051/avg.total.sql) 
[UsageTrendsbyHour.sql](https://github.com/user-attachments/files/35628365/UsageTrendsbyHour.sql)
[UsageTrendsbyDay.sql](https://github.com/user-attachments/files/35628612/UsageTrendsbyDay.sql)

## 1. The Business Task - Ask
* **Problem Statement:** Analyze and identify different riding patterns between Causal Cyclistic bike riders and Member Cyclistic bike riders to create a marketing strategy targeted at converting Casual riders to Member riders.
* **Key Stakeholders:** Lily Moreno, the Cyclistic Marketing Analytics Team, and the Cyclistic Executive Team.

## 2. Data Sources - Prepare
* **Location & Organization:** 12 Public historical trip datasets provided by the Motivate International Inc. bicycle sharing service, merged into one dataset.
* **ROCC Evaluation:**
  * **Reliable & Original:** First-party system data collected from GPS trackers on bike stations on the bikes themselves.
  * **Comprehensive:** Contains thousands to millions entries with start and end timestamps, bike station names, rider type, and coordinates.
  * **Cited:** Dataset includes a full 12-month cycle and any PIIs are removed.

  ## 3. Documentation of Cleaning - Process
  **Tools Used:** Google BigQuery was used to merge, clean, and analyze all of the datasets using SQL as the programming language. Google Sheets and Microsoft Excel were used to visualize the results after analysis.
  * **Paper Trails/Steps:**
   * 1. Merge all datasets into 1 table. [mergeAllfiles.sql](https://github.com/user-attachments/files/35635201/mergeAllfiles.sql)
     2. Clean and remove any missing records, standardize and convert data types and filter out any test rides in the table made in the previous step.[Clean&Convert.sql](https://github.com/user-attachments/files/35636819/Clean.Convert.sql)

  ## 4. The Analysis Summary - Analyze
* **Peak Commute Times:** For Member Riders, the morning or at 8:00 AM, and the evening or at 5:00 PM, are the most common times to be riding. For Casual Riders, 5:00 PM is the busiest hour of the day.[UsageTrendsbyDay.sql](https://github.com/user-attachments/files/35643759/UsageTrendsbyDay.sql)

* **Ride Duration and Volume:** Member Riders take up the majority of the total ride count and usually take shorter duration trips, while Casual Riders take up less of the majority and have longer trips.[avg&total.sql](https://github.com/user-attachments/files/35648160/avg.total.sql)\

* **Peak Commuting Days of the Week:** For Member Riders, the most popular days of the week to commute or bicycle would be on Wednesdays or during the middle of the week, while for Casual Riders, the most popular days to commute would be on Saturdays and Sundays.[UsageTrendsbyDay.sql](https://github.com/user-attachments/files/35648373/UsageTrendsbyDay.sql)

## 5. Data Visualizations - Share
