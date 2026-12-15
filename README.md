
1. Project Overview

This project analyzes over 50 years of Netflix movies and TV shows to uncover content trends, audience preferences, and catalog growth. Using Python for data cleaning and Power BI for interactive visualization, raw entertainment data is transformed into clear, actionable insights that anyone can explore—no technical background required.

2. Business Objectives (Why & What We Are Doing)

Streaming platforms invest billions of dollars into creating and licensing content. To make smart decisions, content teams need to understand what audiences actually watch, how viewer behavior is changing over time, and where the catalog is growing.
What we are doing: We are auditing Netflix's catalog and IMDb audience scores to answer 6 core business questions:
1. Top Performers: What are the top 5 best movies and TV shows overall in the last 50 years?
2. Catalog Growth & Skewness: How many titles are added across the years, and is the catalog heavily skewed toward recent releases?
3. Quality Trends: How has the average IMDb score changed over the last 50 years?
4. Audience Engagement: Are more people voting and engaging on IMDb over time?
5. Content Length: How has the average runtime of movies and episodes changed?
6. Audience Demographics: Does a title's age certification (e.g., PG, R, TV-MA) affect its IMDb rating?

3. Dataset & Metadata (What Data We Have)

The dataset (Netflix.xlsx) contains 5,283 rows (representing individual movies and TV shows) and 10 columns.

Column Name	What It Means (Plain English)	Example
id	A unique tracking code assigned to each title (tm = movie, ts = TV show).	tm84618
title	The official name of the movie or TV show.	Taxi Driver
type	Identifies whether the title is a MOVIE or a SHOW.	MOVIE
description	A brief summary of the plot or storyline.	"A mentally unstable Vietnam War veteran..."
release_year	The year the movie or show was originally released.	1976
age_certification	The official age rating or maturity guideline.	R, PG, TV-14, TV-MA
runtime	The length of the movie (or average TV episode) in minutes.	113
imdb_score	The average audience rating on IMDb (on a scale from 1 to 10).	8.3
imdb_votes	The total number of people who rated the title on IMDb.	795,222
Rating x Votes	(Custom Metric) A weighted popularity score created by multiplying imdb_score by imdb_votes.	6,600,342.6


4. Data Cleaning & Preparation Steps

Raw data often contains hidden errors that can ruin charts and calculations. Before building the dashboard, the data was cleaned in Python (mirroring Power Query steps):
• Removed Unnecessary Columns: Dropped index and imdb_id since they were duplicate row trackers not needed for visual analysis.
• Fixed Spreadsheet Auto-Formatting Bugs: Excel had accidentally converted numeric titles into numbers or dates (for example, turning the movie "22 July" into 2023-07-22 and "3%" into 0.03). All 13 affected titles were restored to their true text names.
• Repaired Garbled Text: Fixed broken text encoding across 98 titles and 827 descriptions (e.g., repairing Pok√É¬©mon back to Pokémon) so everything reads cleanly.
• Fixed Zero-Minute Runtimes: Replaced 0 minute runtimes in 18 TV shows with blank (null) values so they wouldn't artificially drag down average runtime calculations.
• Handled Missing Values Safely: Kept blank cells in age_certification (2,285 rows) and imdb_votes (16 rows) rather than guessing data. Power BI automatically ignores blanks in averages, and blanks are filtered out of age-rating charts.
• Created a Fair Ranking Metric (Rating x Votes): A show with a 9.5 rating from 10 people shouldn't beat a movie with an 8.8 rating from 2 million people. Multiplying the score by total votes ensures the "Top 5" rankings reflect both high quality and massive audience reach.

5. Tools Used

• Python: Automated data cleaning, text repair, and feature engineering.
• Power BI: Interactive dashboarding, DAX calculations, and visual storytelling.
