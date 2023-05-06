# Overview
This is a part of a larger project found [here](https://github.com/cole-titze/releases/wiki/NHL-Game-Predicting-Project).
The premise of this program is to take predicted games calculated by the [Nhl Game Predictor](https://github.com/cole-titze/nhl-game-predictor) and calculate the log loss of each game, for each model's prediction. These log losses are then used by the [api](https://github.com/cole-titze/nhl-odds-web-backend) to compare models.

# Architecture Diagram
![Screenshot 2023-01-28 151133](https://user-images.githubusercontent.com/95884122/215291258-66af75bf-febf-4479-83d1-ae1faeeeb293.png)

This is the overall execution architecture of the program. Entry initializes the objects and injects the dependencies to business logic. The business logic layer calls to the data access layer to grab the predicted games and their outcomes. The business logic then calculates the log loss of each game, for each model, and stores this back in the database. The entities are the objects shared by the layers.