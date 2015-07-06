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
