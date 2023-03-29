# Overview
This is a part of a larger project found [here](https://github.com/cole-titze/releases/wiki/NHL-Game-Predicting-Project).
The premise of this program is to take predicted nhl games and determine the log loss for each one. These log losses are then stored in the datbase to be used by the [api](https://github.com/cole-titze/nhl-odds-web-backend)

# Architecture Diagram
<img width="768" alt="image" src="https://user-images.githubusercontent.com/95884122/206826384-a8b37bc9-25c1-4942-b49b-3019521e038e.png">

This is the overall execution architecture of the program. Entry initializes the objects and injects the dependencies to business logic. The business logic layer gets all of the data using the nhl data service. It then translates the responses into objects that get stored into the database using the data repository. The repository is able to get and cache data from the database for the business logic to use. The repository also takes the data collected by the business logic and stores it to the database. The entities are the objects shared by the layers.