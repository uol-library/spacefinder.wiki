## What is Spacefinder?

Spacefinder is a Ruby on Rails web application developed by the University of Cambridge. It uses a postgreql database to store details for 213 “spaces” in Cambridge which students may wish to use for study or to meet with others. These range from Bars and pubs to the University’s own coffee shops and libraries. 

https://spacefinder.lib.cam.ac.uk/

The application user interface has a list of spaces and shows their location on a map. Users can filter the list of spaces based on noise level, facilities and atmosphere using controlled vocabularies. Spaces are sorted based on their proximity to users (if geolocation of users is possible/permitted). Details for spaces include descriptions, addresses, contact details and opening hours. 

## What is this repository?

This repository contains a rewrite of the code in the Cambridge application's UI - the Rails app has been replaced by a single JSON data file which loads data for all spaces (instead of loading them 35 at a time) and improves filtering and searching by having all the data available and performing all these actions on the client using Javascript.

The project was initiated by the University of Leeds library to explore the possibility of using the Cambridge app in Leeds, but adoption of the full Rails stack was not possible at the time.
