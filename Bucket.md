# Bucket

> Ongoing : /

## Recurrent

* Global Design review : make sure that the global design of the program/database is still relevant
* Data Exploration : Using the tools I have, do some exploration of the data of the current season, and think about writing some articles about it
* Performance Review : Analyse the performances of the predictors on the new games. Why did they fail ? Which ones are good for what ? etc... Here again, write the report as a kind of article, especially if I decided to have a blog about this

## SOON

### Data Gathering

* Read the data from footdata (possibly mutlple things here)
* Add the possibility to 
* Checking data : all values can be none. Missing mandatory values are filled with None ?
* [while doing the things need it] make the data checking more 'flexible'

### Data Exploration

* Do some fun analysis about the *pronos* seasons (eg. Best on all seasons with/without missing data simulated; most predictable teams, least predictable teams, any funny habit like 'bordeaux never loses', which matches got correctly predicted by no one, amount of points for each match day ==> some easier to predict? )  **DEADLINE** : 07/31 ; with mail ready to send!
    *Note : This will need to count the points for each pronos and stuff. Prepare the functions to count that (for each day, each season, etc...) and find how to store it in the database*



### Feature Engineering and predictions

* Compute Elo Score for each team for each match (how to store these statistics) **DEADLINE** BEFORE 07/31
* Use Elo Score to predict Result & Score (how to get score?) **NEED** Elo Score **DEADLINE** 07/31

* How to have predictors in db ? Need to store detail about them ? Need to have specific structure in code as well ?
* How to have the different data in db ?


## MIDDLE

* Research about MongoDB good practices and tips to improve the database

* Guess Result directly from Other pronos ( BigCheater v1 )
     * Research : how to deal with missing features in training data
     * Research : how to deal with partial input data at deciding time
     * Research : Model Selection

* Improve BigCheater [...]

* Add Score in Big Cheater (BiggerCheater v1)

* Improve Elo

* Add possibility to easily generate predictions for the next games (select by matchday/number/???)
  	 	
* Create an automatic report of how well did my predictors improve for the last matchday


## FAR
* DeepFootball : DeepLearning techniques applied to football analysis -- lots to do here, but that is the project goal!


## HYPO 

* Read twitter/articles to figure out journalist/crowd opinion on the data
* Automatically generated reports -- figure out what are the meaningful strategies
* Have twitter bots to send my predictions and statistics (either out of nowhere or as answer to some tweets -- especially if I have a plan to earn money, that could be great marketting ~ (or just a blog that I hope can have many viewers)



NOTE : 

How to handle predictors ?

module predictors --> one file for each predictor

All predictors should be a class implementing the same base class (so that can be trained on data easily, get result, etc..)

in __init__.py or in a specific file, import all usable predictors, build a dictionary to match predictor name with the predictor, and a function that compares them, or give result just based on name etc....

