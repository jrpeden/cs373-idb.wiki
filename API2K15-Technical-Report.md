# API2K15 Technical Report
The API2K15 team is:
+ Perry Feng
+ Brandon Gottesman
+ Zach Okruhlic
+ John Peden
+ Josh Tiras

## Introduction
### The Problem
For this project, we must create an IMDB-style database and website to track something. We chose to track National Basketball Association (NBA) statistics for the 2014-2015 season. We are organizing our data into three models, which are **players**, **teams**, and **games**. Our models and the RESTful API we use to access them are described in more detail below.
### Use Cases

## Architecture

### Hardware
The site is currently being hosted on [Rackspace's](http://www.rackspace.com/) cloud servers at IP address [104.130.5.247](http://104.130.5.247), which can be translated by accessing URL [http://api2k15.me](http://api2k15.me). Ubuntu 14.04 is the operating system running on this server instance and one gig of RAM is allocated for the VM. Please contact [Joshua Tiras](mailto:joshua.tiras@utexas.edu) if needing access to the cloud’s control panel or server instance. (If Josh is unavailable, then contact [Brandon Gottesman](mailto:brandon.gottesman@gmail.com).) Servers can only be accessed via. SSH with a predefined user name and public key.

### Software
[Bootstrap](http://getbootstrap.com/) and [AngularJS](https://angularjs.org/) are rendering the front-end of the site, while [Python 3.4](https://www.python.org/download/releases/3.4.0/) and [MySQL](https://www.mysql.com/) are handling the back-end. The HTTP microframework [Flask](http://flask.pocoo.org/) is serving the overall application.

[Github](https://github.com/) is hosting the repository for the application at [https://github.com/jrpeden/cs373-idb](https://github.com/jrpeden/cs373-idb). The structure of the overall application is as so:

- cs373-idb
	- __init__.py  // initializes the application and handles routes served by Flask
	- static 
		- vendors // contains third party libraries and packages
	- templates // contains front-end views

Our tables are implemented using [Angular UI Grid](http://ui-grid.info/).

## Design
### Our Restful API
### Models

## Tests

## Data Analysis
For the player info data, we scraped from http://espn.go.com/nba/teams, http://twitter.com, and http://youtube.com

From the espn site, we obtained general statistics for each player. We started from teams and scraped on a per team basis every player on the roster. With each player, we also included several highlights of their basketball career, which were scraped from Youtube. And finally, we scraped Twitter to get player twitter profile links.

The scraping was done using python. We used beautifulSoup, which is a library that allows you to analyze the DOM of a particular page. We started from the nba teams page, went to each player's roster page, and scraped the data. At the same time, we also included Youtube and Twitter. We then added that to the information to a map and in the end, mapped player name to their statistics represented in a map in a general all_players map. An issue that was presented to us was the fact that on the roster page, there are some people that was just recently drafted in the recent weeks and weren't on the 2014-2015 NBA season roster. To fix this, we found out that those people that aren't on the most recent season's roster didn't have a headshot in team uniform. Using this information, we were able to detect whether someone had a headshot, and if he didn't, they were a new draft and wasn't on the roster for the 2014-2015 NBA season and as a result, wasn't included in the data.
