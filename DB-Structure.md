
# Description of the structure of the Database

## Database choice

The structure for the persistant data is not fixed : I don't know know which measures will I want to use as features, and it is 100% sure that I will want to add information in the future.

A relational database could eventually still have worked - and would maybe be better for some parts of the project ? - using for example a 'Entity Attribute Value' model to have the required flexibility for the features and measures. This would however be troublesome to manage, and would probably make me lose much of the advantages that a SQL database offer.

Therefore I decided to use a NoSQL database system, and I chose MongoDB with no real reasons for that choice (popular, used in old code in my company...) It's a good opportunity to learn more about this new, trendy database systems that I never used yet.

<br>

The data can thus be stored very flexibly - and doesn't truly have a *schema*, but it is only possible to use it efficiently if it has a bit of structure.

*Note : Since I have no experience designing this kind of database, it is likely that this  data strcture will change. Especially, maybe my design will be too closed to a relational database schema. * 

This is a very complete structure, and probably not all the fields will be directly included.

## Structure of the data

### Matchs

I have a collection for matchs. Here are the fields that will have the documents:

* teamA, teamB : name of the teams taking part in the game.
* Local : name of the local team or 'Neutral'
* Date : date of the match
* Competition : Name of the competition
* MatchDay : MatchDay number or name (1/8 finals for example)
* Result : embded document describing the result of the game
* Context : embded document describing the context of the game for both teams

Other fields may include : Stadium and city, referee, time of the game, weather, etc...

#### Result

This embded document is used to store the result of the game :

* teamA_goals, teamB_goals : number of goals scored by each team
* Winner : 0 or 'Draw' if draw, 'teamA/B' or 'A/B'
* Statistics : document storing all the statistics of the game

#### Context

Embded documents whith 2 fields, each being a document storing information about the team for this specific game. It is used to describe the condition of the teams for both of these games and will contain most of the features used for the predictions.

Example of fields in these documents :

* Player missing
* Elo Score
* Number of games in the past 10 days
* Number of points in the past 5 matchs
* Current ranking
* etc...

### Clubs

This collection contains a document for each team. Here are the fields :

* Name
* Short Name
* Long Name
* Logo
* Seasons : list the team for each seasons

#### Season :

* Competitions + info about latest status in the competition
* Players

##### Statistics

* Name
* Arrival_date
* Depart_date
* games played (plus : titu, remp, how long)
* Current Status : Able, Hurt, With National Team
* different statistics, ...
* Salary
* Arrival price
* Position

* Note : The coach (and eventually other staff) should be considered as 'members'

### Competition

One competition for each year! (ex Ligue1 2010-2011 is one competion)

* Name
* List of documents for team+rankings and stats for each matchday