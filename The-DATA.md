I currently have complete DATA for Ligue 1 : 11/12 --> 15/16

I will most likely add data from other ligues for the same season.

For all leagues:

* Current Season is used for EVALUATION (best example of unseen data, since I really never saw it, they didn't happen at prediction time

* season 15/16 is used for VALIDATION, Model Choice and parameter tuning. --> I don't know how well my methods perform before I use them in real world --> cannot really safely use it

* all previous seasons (4 seasons) are used for training. I can either train data only with the targeted ligue, or with the complete data --> not sure all leagues have the same football. (could be interesting. But I think these things should be captured by the model, not cheated by the training selection. or give the country as input!)


Note : if I want to capture the trends in the different seasons (if such a thing exist, like 11/12 had no goals), I will need to handle the data differently ?
