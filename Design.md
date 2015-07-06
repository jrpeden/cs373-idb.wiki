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

#### UI-Router

AngularUI Router is a routing framework for AngularJS, which allows you to organize the parts of your interface into a state machine. Unlike the $route service in the Angular ngRoute module, which is organized around URL routes, UI-Router is organized around states, which may optionally have routes, as well as other behavior, attached.

States are bound to named, nested and parallel views, allowing you to powerfully manage your application's interface.

Check out the sample app: [Sample](http://angular-ui.github.io/ui-router/sample/)

#### Slack

We use [Slack](https://slack.com/) for communication within our project group. Slack is ideal because we can have dedicated channels for specific use cases. This way we never have too much unnecessary information in one place, keeping our discussions focused on specific topics. We have a general channel for communication and issues we found that were relevant to the whole team, a dev channel so we could see a list of all commits made by the entire team as well as issues people opened and closed, and a random channel for any off-topic conversations. Slack also has direct messaging so that when we need to talk to a specific person, we can directly message that team member. Slack also makes it easy to send files and code between team members.