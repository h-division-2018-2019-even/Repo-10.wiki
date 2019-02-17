# Weights assigned to prioritize objectives:
|Objectives|Weightage|
|---|---|
|Monitoring Performance|9|
|Detection of Obstacles|7|
|Interactive|6|
|User Friendly Interface|8|
|Portable|4|
|Rugged|5|

# Pugh Chart
|Objectives|Weightage|Design Idea 1|Design Idea 2|Design Idea 3|Design Idea 4|
|---|---|---|---|---|---|
|Monitoring Performance|9|++|+|Reference|++|
|Detection of Obstacles|7|+|++|Reference|+|
|Interactive|6|+|-|Reference|+|
|User Friendly Interface|8|++|+|Reference|-|
|Portable|4|+|-|Reference|+|
|Rugged|5|+|+|Reference|++|
|+Score|=|56|36|Reference|45|
|-Score|=|0|10|Reference|8|
|Total|=|56|26|Reference|37|

# Justification of Pugh Chart:
|Design|Objective|Score Given|Justification|
|---|---|---|---|
|1.|Monitoring Performance|++|Every action of the bot will be smoothly monitored|
||Detection of Obstacle|+|Obstacle will be detected only at a very near range|
||Interactive|+|It displays only some important messages/indication to user|
||User Friendly Interface|++|It has a very simple mechanism and concept which is understandable to the user|
||Portable|+|It is not heavy and can be carried easily but it has sophisticated components that need to be taken care of|
||Rugged|+|It has a rough surface to endure the force while digging|
||||
|2.|Monitoring Performance|+|Some action of the bot will be monitored|
||Detection of Obstacle|++|Obstacle will be detected only at a greater range|
||Interactive|-|It does gives messages to user.It only indicates any obstacle and process completion|
||User Friendly Interface|+|It has some simple and some complex mechanism may be understandable to the user|
||Portable|-|It cannot be carried around easily|
||Rugged|+|It has a rough surface to endure the force while digging|
||||
|3.|Monitoring Performance|++|Every action of the bot will be smoothly monitored|
||Detection of Obstacle|+|Obstacle will be detected only at a very near range|
||Interactive|+|It displays only some important messages/indication to user|
||User Friendly Interface|-|It has a complex mechanism difficult for user to understand|
||Portable|+|It is not heavy and can be carried easily but it has sophisticated components that need to be taken care of|
||Rugged|++|It has a very rough surface to endure the force while digging and carrying the material|
||||

## Selected Design:
Keeping in mind the Scores the selected design is Design 1.

# Clustering of Functions and Sub-Functions:
![](https://github.com/h-division-2018-2019-even/Repo-10/blob/master/glass.png)

# List of Sub-functions:
1. Navigation of Bot
2. Obstacle Detection
3. Moisture Detection
4. Digging
5. Storage

# Functional Tree VS Sub-Components
![](https://github.com/h-division-2018-2019-even/Repo-10/blob/master/Picture1.png)
VS
![](https://github.com/h-division-2018-2019-even/Repo-10/blob/master/subc.png)