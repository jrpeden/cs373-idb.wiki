# API2K15 Technical Report
The API2K15 team is:
+ Perry Feng
+ Brandon Gottesman
+ Zach Okruhlic
+ John Peden
+ Josh Tiras

## Introduction
### The Problem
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
-how i scraped
-what tool use
-data gathered

