# NHL API Integration and Exploratory Analysis

## Overview
This project demonstrates how to acquire and analyze sports data directly from a web API. The default selection is the Chicago Blackhawks, and another NHL team can be selected by changing the TEAM variable.

## Data source
NHL public schedule endpoint used in the original project: `https://api-web.nhle.com/v1/club-schedule-season/CHI/now`. The current season and retrieval date are printed when the notebook runs. No API key or downloaded dataset is required.

## Methods
- Retrieve data with a GET request and validate the response.
- Normalize nested JSON with pandas.
- Convert dates and score columns to appropriate types.
- Filter to completed regular-season games with valid scores.
- Check duplicate game IDs and summarize home-team wins and total goals.
- Visualize home versus away wins, the distribution of combined goals, and scoring over time.

## How to run
1. Install the root requirements file.
2. Open [nhl_api_analysis.ipynb](nhl_api_analysis.ipynb) from this project folder.
3. Set TEAM to an NHL club abbreviation, or retain CHI.
4. Run all cells with internet access.

## Tools
Python, requests, pandas, matplotlib, Jupyter Notebook.

## Limitations
The live schedule changes over time, so results may not be identical on future runs. Only completed and valid regular-season games are analyzed; this is descriptive and not a prediction model. The source API's structure and availability may change. Live API execution has not been verified after the portfolio cleanup.

## Acknowledgment
Portfolio adaptation of graduate data wrangling coursework.
