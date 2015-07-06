# API2K15 Technical Report
The API2K15 team is:
+ Perry Feng
+ Brandon Gottesman
+ Zach Okruhlic
+ John Peden
+ Josh Tiras

## Introduction

### The Problem

In our increasingly data-driven daily lives, statistics play a more important role than ever in informing our decisions and opinions. Basketball fans especially are looking for more and more data to support why their favorite player is the best, or why a rival team is actually inferior. While this data is theoretically available online, in practice many sources vary wildly in both quality and format. Inspired by the thoroughness and style of IMDB.com, we aim to present our users with a complete resource for researching statistics and accessing media related to their favorite players, teams, and games. Our initial launch focuses on the 2014-2015 NBA season, since that data is the most current and relevant to our users' interests. In addition to statistics, we provide extensive related media such as player highlights, team social media feeds, and more.

### Use Cases

At the most basic level, our goal is to provide a typical user a comprehensive page about a player, team, or game. The dominant feature of that page is statistical information collected from the most recent NBA season. In addition, the user can view extensive supplementary media for the topic of the individual page. Since all of the individual pages are extensively linked to related individual pages, the user can move easily from a game page to a team page to a player page as needed. While search functionality will be available, for this phase the user can find all of the related information they need with the smallest possible number of clicks.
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

Our tables are implemented using [Angular UI Grid](http://ui-grid.info/). For Phase 1, the static example data is stored within the controller for the tables themselves. Going forward, the database that we implement will provide more extensive data.

####UI-Router

AngularUI Router is a routing framework for AngularJS, which allows you to organize the parts of your interface into a state machine. Unlike the $route service in the Angular ngRoute module, which is organized around URL routes, UI-Router is organized around states, which may optionally have routes, as well as other behavior, attached.

States are bound to named, nested and parallel views, allowing you to powerfully manage your application's interface.

Check out the sample app: [Sample](http://angular-ui.github.io/ui-router/sample/)

#### Slack

We use [Slack](https://slack.com/) for communication within our project group. Slack is ideal because we can have dedicated channels for specific use cases. This way we never have too much unnecessary information in one place, keeping our discussions focused on specific topics. We have a general channel for communication and issues we found that were relevant to the whole team, a dev channel so we could see a list of all commits made by the entire team as well as issues people opened and closed, and a random channel for any off-topic conversations. Slack also has direct messaging so that when we need to talk to a specific person, we can directly message that team member. Slack also makes it easy to send files and code between team members.

## Design

[Apiary](https://apiary.io) provides a convenient way to mock up and test a RESTful API. Using the in-site API Blueprint Editor, a mock-up can be generated, documented, and shared with team members. Apiary is very friendly for collaborative design, instant API mock, generating documentation, integrating code samples, debugging, and automated testing. Apiary boasts that using their site, you can write an API in 30 minutes and share the API with your teammates or customers. The API mock allows your users to take your API for a spin without writing any code. Based on their feedback, you can iterate, rinse & repeat. Coding can wait until you know what your developers really need. The API Blueprint is the DNA for your API: powerful, open sourced and developer-friendly. Apiary provides the ease of Markdown combined with the power of automated mock servers, tests, validations, proxies, and code samples in your language bindings.

### Our Restful API

#### API Endpoints

### Models

These are the models we are using, with descriptions of the corresponding attributes and relationships:
#### Player

**Description**: This model represents an individual NBA player and includes performance data, media links, and relationships to other models.

**Attributes**
+ **name** - The player's full name.
+ **position** - The player's position on their team.
+ **player_number** - The player's number on their team.
+ **current_team** - The team that the player was playing for at the end of the season.
+ **age** - The player's current age.
+ **weight** - The player's current weight.

#### Team

**Description**: This model represents one of 30 NBA teams and includes aggregate season data, media links, and relationships to other models.

**Attributes**
+ **attr1** - desc1
+ **attr2** - desc2
+ **attr3** - desc3

#### Game

**Description**: This model represents one game played during the 2014-2015 season and includes game data, media links, and relationships to other models.

**Attributes**
+ **game_id** - The unique identifying number for the game.
+ **home_team** - The full name of the home team.
+ **home_score** - The home team's score for this game.
+ **away_team** - The full name of the away team.
+ **away_score** - The away team's score for this game.
+ **date** - The date on which the game was played, in "Month DD, YYYY" format.


## Tests

## Data Analysis
For the player info data, we scraped from http://espn.go.com/nba/teams, http://twitter.com, and http://youtube.com

From the espn site, we obtained general statistics for each player. We started from teams and scraped on a per team basis every player on the roster. With each player, we also included several highlights of their basketball career, which were scraped from Youtube. And finally, we scraped Twitter to get player twitter profile links.

The scraping was done using python. We used beautifulSoup, which is a library that allows you to analyze the DOM of a particular page. We started from the nba teams page, went to each player's roster page, and scraped the data. At the same time, we also included Youtube and Twitter. We then added that to the information to a map and in the end, mapped player name to their statistics represented in a map in a general all_players map. An issue that was presented to us was the fact that on the roster page, there are some people that was just recently drafted in the recent weeks and weren't on the 2014-2015 NBA season roster. To fix this, we found out that those people that aren't on the most recent season's roster didn't have a headshot in team uniform. Using this information, we were able to detect whether someone had a headshot, and if he didn't, they were a new draft and wasn't on the roster for the 2014-2015 NBA season and as a result, wasn't included in the data.
