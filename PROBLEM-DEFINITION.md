# PHASE 1
# Problem Definition:

## Case study 
1. Need Statement:“Excavation Bot”
2. Designers: Ananya Choudhury, Aayush Rajwade, Ajay S Bakshi, Abhishek Shinde
3. Client(s): Madhu Asundi(Guide)
4. Users: Scientists and Engineers

              Table 1. Questions for Client

|Questions for Clients|Answers|This Question helps the Designer to|
|---|---|---|
|What is the purpose of the Excavation Bot?|The excavation bot can be used in lot of tasks like collection if samples,sand ,gravels and can store the information |Identify client's objective|
|What will be the approximate cost to make it?|It costs around 4000 |Identify client's objective|
|How will this benefit the users?|It will help to collect the material excavated |Identify client's objective|
|What are the features expected in the model?|It should have user friendly interface and sense the obstacles.|Identify client's objective|
|What would be the maximum weight?|The weight should not exceed 1.5 kg |Identify Constraints|
|How deep should the excavation bot dig?|It should dig at least 5 cm. |Identify Constraints|
|What is the required durability of the bot?| It should work for 3 hours continuously|Identify Constraints|
|Should the bot be remote controlled or can be controlled by any computer?| It will be remote controlled|Establish Functions|
|How should the device interact with the user?|It should input data from the user and indicate necessary messages and display message on process completion |Establish Functions|
|What information can the bot extract?|The weight of material collected  |Establish Functions|


                Table 2. Information gathered from research and customer interaction

|Observation and from Lit.Survey|Requirements|
|---|---|
|The weight the product| The weight should be about 1.5 kilograms. |
|Based on cost of completing similar products in the market| Such products approximately cost around rupees 4000|
|Based on the mode of operation|The bot should be remote controlled. |
|The power source required|It should work with both AC and DC supply |
|The depth the bot can dig|The bot generally digs about 5 cm. |
|Based on other similar products the storage capacity of the excavator| It approximately collects and stores about 100 grams|

## 1.1 Design Objectives:

* Monitoring the performance of the bot.
* Detection of any obstacles.
* The bot should be interactive in nature.
* The bot should have user-friendly interface.
* The bot should be portable.
* Rugged in nature

## 1.2  Pair-Wise Comparison Chart:

|Goals|Monitoring Performance|Detection of Obstacles|Interactive|User-Friendly Interface|Portable|Rugged|Score|
|---|---|---|---|---|---|---|---|
|Monitoring Performance|***|1|1|1|1|1|5|
|Detection of Obstacles|0|***|1|1|1|1|4|
|Interactive|0|0|***|1|1|1|3|
|User-Friendly Interface|0|0|0|***|1|1|2|
|Portable|0|0|0|0|***|1|1|
|Rugged|0|0|0|0|0|***|0|

Therefore the objectives of an Excavation Bot according to their decreasing value of importance are:
1. Monitoring the Performance
2. Detection Of Obstacles
3. Interactive in nature
4. User-Friendly Interface
5. Portable
6. Rugged in nature

Based on the information gathered through interaction with client, initial survey and completing phase 1.1 the problem statement is formulated as follows 
“Design an Excavation Bot that should monitor its performance, detect any obstacles, should have an Interactive User-friendly Interface, portable and rugged in nature.”

## 1.3 Constraints:
1. The cost should be at most 4000.
2. The excavation bot should not exceed 1.5 kilograms.
3. The Bot should dig at least as deep as 5 cm.
4. The capacity of the bucket should be at least 100 grams.
5. The storage where the material is collected should be at least 500 grams.
6. The bot should work continuously for 3 hours.

**Revised Problem Definition:** 
“Design an Excavation Bot that should monitor its performance, detect any obstacles, should have an Interactive User-friendly Interface, portable and rugged in nature. The Bot should not weigh more than 1.5 kilograms and it should cost not more than 4000, it should dig at least deep as 5 cm and carry 100 grams of the material and collect 500 grams in the storage. ”


## 1.3 Functions:

1. Navigation through Remote- control.
2. Lowering the Bucket and running the vehicle forward.
3. Sensing any obstacles in the path.
4. Raising the bucket while watching for hitting nothing at the delivery point
5. Executing the motion of the bucket
6. Dumping the loaded material at the specified storage.
7. Indicate process completion

**Revised Problem Definition:** 
“Design an Excavation Bot that should monitor its performance, detect any obstacles, should have an Interactive User-friendly Interface, portable and rugged in nature.The Bot should not weigh more than 1.5 kilograms and it should cost not more than 4000, it should dig at least deep as 5 cm and carry 100 grams of the material and collect 500 grams in the storage. The excavation bot should navigate through remote control, lower the bucket to collect the material and move forward, sense any obstacles, raise the bucket if its hitting anything, execute the motion of the bucket and dump the material at specified point. It should display a message after process completion. ”

 