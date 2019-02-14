## Black Box:

![](https://github.com/h-division-2018-2019-even/Repo-10/blob/master/Screenshot%20(7).png)

## Main Functions:
* Read Commands and Directions from user
* Navigation of the Bot
* Detection of obstacles
* Sensing the moisture in soil
* Lifting up/down the arms of the excavation bot
* Digging the soil and collecting it
* Collection of the excavated material in the storage
* Process Completion

# Glass box
![]( https://github.com/h-division-2018-2019-even/Repo-10/blob/master/glass.png)

## FUNCTIONAL TREE
![](https://github.com/h-division-2018-2019-even/Repo-10/blob/master/Picture1.png)

# User Interaction-System Behavior Chart
|S.No.|User Interaction|System Behavior|
|---|---|---|
|1.|Switch On|The Excavation Bot starts|
|2.|User gives Directions/Commands|System reads the Commands and Directions|
| | |The bot starts moving in the given direction and to the said location|
| | |Indication given if any obstacle detected in the path|
|3.|According to the indication of any obstacle, the bot is navigated safely|The Bot avoids any obstacles and reaches its destination point|
|4.|The user gives command to excavate/dig|The bot starts digging the soil|
| | |The excavated material i.e. soil, gravels, sand etc. are collected|
| | |Moisture detection for the collected material is done|
| | |It displays the moisture test results|
|5.|The user gives command to excavate and collect the material if moisture test is successful|Material is excavated and collected|
|6.|The user gives command to return to the source destination|The bot moves back to the source|
|7.|The bot is commanded to lift down the arms and dump the collection in a storage| The bot dumps the collected material in the storage|
| | |Process Completion message is displayed|
|8.|Switch Off|The bot stops|

## Morphological Chart:

![]( https://github.com/h-division-2018-2019-even/Repo-10/blob/master/Screenshot%20(42).png)

## Designs:
1. Locomotion(Mean 4)+Digging(Mean 1)+Lifting(Mean 1)+Wireless Control(Mean 2)+Obstacle Detection(Mean 2)+Moisture Detection(Mean 1)
![](https://github.com/h-division-2018-2019-even/Repo-10/blob/master/IMG_20190213_232017.jpg)


2. Locomotion(Mean 3)+Digging((Mean 1 and Mean 2)+Lifting(Mean 3)+Wireless Control(Mean 2)+Obstacle Detection(Mean 2)+Moisture Detection(Mean 1)
![](https://github.com/h-division-2018-2019-even/Repo-10/blob/master/IMG_20190213_232021%20(2).jpg)

3. Locomotion(Mean 2)+Digging((Mean 3)+Lifting(Mean 2)+Wireless Control(Mean 1)+Obstacle Detection(Mean 1)+Moisture Detection(Mean 1)
![](https://github.com/h-division-2018-2019-even/Repo-10/blob/master/IMG_20190213_232031.jpg)

4. Locomotion(Mean 4)+Digging((Mean 4)+Lifting(Mean 2)+Wireless Control(Mean 2)+Obstacle Detection(Mean 3)+Moisture Detection(Mean 2)
![](https://github.com/h-division-2018-2019-even/Repo-10/blob/master/IMG_20190213_232012.jpg)