# Weights assigned to prioritize objectives:
|Objectives|Weightage|
|---|---|
|Monitoring Performance|9|
|Interactive|6|
|User Friendly Interface|8|
|Portable|4|
|Rugged|5|

# Pugh Chart
|Objectives|Weightage|Design Idea 1|Design Idea 2|Design Idea 3|Design Idea 4|
|---|---|---|---|---|---|
|Monitoring Performance|8|++|+|Reference|++|
|Interactive|6|+|+|Reference|+|
|User Friendly Interface|7|++|+|Reference|-|
|Portable|4|+|-|Reference|+|
|Rugged|5|+|+|Reference|++|
|+Score|=|45|26|Reference|36|
|-Score|=|0|4|Reference|7|
|Total|=|45|22|Reference|29|

# Justification of Pugh Chart:
|Design|Objective|Score Given|Justification|
|---|---|---|---|
|1.|Monitoring Performance|++|Every action of the bot will be smoothly monitored|
||Interactive|+|It displays only some important messages/indication to user|
||User Friendly Interface|++|It has a very simple mechanism and concept which is understandable to the user|
||Portable|+|It is not heavy and can be carried easily but it has sophisticated components that need to be taken care of|
||Rugged|+|It has a rough surface to endure the force while digging|
||||
|2.|Monitoring Performance|+|Some action of the bot will be monitored|
||Interactive|-|It does gives messages to user.It only indicates any obstacle and process completion|
||User Friendly Interface|+|It has some simple and some complex mechanism may be understandable to the user|
||Portable|-|It cannot be carried around easily|
||Rugged|+|It has a rough surface to endure the force while digging|
||||
|4.|Monitoring Performance|++|Every action of the bot will be smoothly monitored|
||Interactive|+|It displays only some important messages/indication to user|
||User Friendly Interface|-|It has a complex mechanism difficult for user to understand|
||Portable|+|It is not heavy and can be carried easily but it has sophisticated components that need to be taken care of|
||Rugged|++|It has a very rough surface to endure the force while digging and carrying the material|
||||

## Selected Design:
Keeping in mind the Scores the selected design is Design 1.

# Clustering of Functions and Sub-Functions:
![](https://github.com/h-division-2018-2019-even/Repo-10/blob/master/glass1.png)

# Functional Tree VS Sub-Components
![](https://github.com/h-division-2018-2019-even/Repo-10/blob/master/Picture1.png)
VS
![](https://github.com/h-division-2018-2019-even/Repo-10/blob/master/subc.png)

# List of Sub-functions:
1. Navigation of Bot
2. Digging and Storage

# Sub-System Interaction Table:

||Navigation Of the Bot|||
|---|---|---|---|
||Digging&Storage|
|Energy Interaction|Yes|
|Data Interaction|Yes|
|Material Interaction|Yes|
|Spatial Interaction|Yes|

Justification:
When the bot is moving it has no energy interaction with obstacle&moisture detection as it only senses and sends back message therefore data interaction is present. 
When the bot is moving it needs energy to dig and store the soil/material therefore both energy and material interaction is involved. The user needs to give commands as to where and when to excavate so data interaction is also present. The material is collected in a storage which involves spatial interaction.


||Digging&Storage|||
|---|---|---|---|
||Navigation of Bot|
|Energy Interaction|Yes|
|Data Interaction|Yes|
|Material Interaction|Yes|
|Spatial Interaction|Yes|

Justification:
When the bot is moving it needs energy to dig and store the soil/material therefore both energy and material interaction is involved. The user needs to give commands as to where and when to excavate so data interaction is also present. The material is collected in a storage which involves spatial interaction.
Energy to dig and store the soil/material therefore both energy and material interaction is involved. The user needs to give commands as to where and when to excavate so data interaction is also present. The material is collected in a storage which involves spatial interaction.
