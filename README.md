# Cyclistic Bike Share Analysis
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

* **Favorite Starting Positions for Riders:** Casual riders begin riding heavily around scenic waterfront corridors, parks, and major tourist attractions. The single most popular starting station is Streeter Dr & Grand Ave [FavoriteStartingPostions.sql](https://github.com/user-attachments/files/35650003/FavoriteStartingPostions.sql)

* **Peak Commuting Days of the Week:** For Member Riders, the most popular days of the week to commute or bicycle would be on Wednesdays or during the middle of the week, while for Casual Riders, the most popular days to commute would be on Saturdays and Sundays.[UsageTrendsbyDay.sql](https://github.com/user-attachments/files/35648373/UsageTrendsbyDay.sql)

## 5. Data Visualizations - Share
* **Peak Commuting Hours of the Day for Casual and Member Riders: ** <img width="3921" height="1504" alt="Picture4" src="https://github.com/user-attachments/assets/2e8bc8b8-f17b-4c7a-baa8-46bc8ea34bc3" />

* **Peak Commuting Days of the Week for Casual and Member Riders: ** <img width="2065" height="1278" alt="PeakCommutingDays" src="https://github.com/user-attachments/assets/a1344427-0b25-4e24-9d09-8b26ca7e35fb" />
## 6. Top 3 Recommendations - Act
1. A marketing campaign advertising a Summer Membership program can be targeted towards Casual riders since they tend to commute for leisure purposes rather than practical, daily use.
2. A program can be made to incentivize and reward Members for longer ride times. Casual riders have been found to have longer duration rides and a membership benefit that rewards their longer use to encourage them to purchase.
3. A timed script can be made in the app to send notifications to Casual Riders on different Membership options around the evening when they are most likely to be using the app.
