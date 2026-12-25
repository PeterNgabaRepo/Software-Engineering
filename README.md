# 447-Project
Covid Dashboard Web App for CMSC 447

A Flask web app that maps COVID-19 cases, vaccinations and transmission level by U.S. county. It was a UMBC team project for CMSC 447 (Software Engineering) in spring 2022.

## How it works

- pandas loads the daily county data into a SQLite table named `covid` (`app/__init__.py`, `app/schema.sql`).
- SQL queries pull every county for one date, fill gaps from the 14 days before it, and look up one county by state and name.
- Leaflet draws the results on state and county maps.

## Setup

1. Use Python 3.11 or older, because the code imports `distutils`.
2. Install the packages: `pip install flask pandas numpy pytz`
3. Set your own COVID Act Now key: `export COVID_ACT_NOW_API_KEY=YOUR_API_KEY_HERE`
4. Replace `YOUR_MAPBOX_TOKEN_HERE` in the three files in `app/static/maps/` with your own Mapbox token.
5. Put `counties.timeseries.csv` (COVID Act Now), `states_data.json` and `counties_data.json` (map outlines) in the project folder. They are not in this repo.
6. Run `flask --app app run`

**Status:** this is a 2022 class project and is not maintained. It has not been run again since the keys were replaced with placeholders, and the data service may have changed.

## Credits

- Dustin Mahmot and Sharon Liu: most of the commits
- Peter Ngaba: SQLite table and queries, committed by Dustin

This is a fork of [dmahmot/447-Project](https://github.com/dmahmot/447-Project). The team's original notes are below.


  ## THE MAP

Followed this tutorial - https://leafletjs.com/examples/choropleth/

- Most of the changes here are inside home.html
- Inside html files, anything inside of <script> tags is where you can use javascript
  
- In the header of base.html, leaflet.css and leaflet.js (map stuff) are included and extended to all html files
- In home.html
  
  - line 5 \<div id="map"> \</div> is where the map should show up on the page
       
  - line 30 and on is the map code
  
  ### Map Functions and Stuff
    - map('map') links to the div (I think) 
    - titleLayer() is what builds the main layer of the map
    - getColor(), style(), highlightFeature(), resetHighlight(), zoomToFeature(), and onEachFeature()
      - these are used for specific features of the map
    - geoJson() is where where we pass a geoJson variable
      - a ***geoJson variable*** contains data for the outline of each state county, as well as our data we want to pass to the map
      - this is the giant statesData countiesData variables
    - control() creates a "control" variable, ours is called ***info***
      - all the code below control() is for the live pop up stuff you get when you hover over something
      
      
