This project has unit Testing classes created to validate different levels of ParserLog functionality. I was applied the Xunit library.

The first test level was created to test log pattern recognition and grouping different data.

The second test level envolving to read fake files and verify it is code grouping correctly data in a unique kind of log.

The third level involving to use real files and apply filters to validate and separated in different groups of data.

## LogRecordTest 

> The purpose of these test cases is to verify that the code correctly identifies the type of record and extracts parameters from the data.

* Need to identity "InitGame" items log;
* Need to identity "WorldKill" items log;
* Need to identity "PlayerKill" items log;

![Screenshot (51)](https://github.com/AlexandreBartie/CLOUDWALK-Challenge-ParserLog/assets/56951490/9e220eba-e38e-4f1c-9f28-5dd8cfdedb72)

## WorkKillTest

> The purpose of these test cases is create fake files that simulate different scenarios of the same kind of log and validate if the system knows to manager this variations when WORLD kill PLAYER.

* Need to check counts using PLAYER filters;
* Need to check if PLAYERS are listed in alphabetical order;

![Screenshot (52)](https://github.com/AlexandreBartie/CLOUDWALK-Challenge-ParserLog/assets/56951490/aa454be0-515e-4451-b864-239080e6db88)

## PlayerKillTest

> The purpose of these test cases is create fake files that simulate different scenarios of the same kind of log and validate if the system knows to manager this variations when PLAYER kill PLAYER.

* Need to check counts using KILL filters;
* Need to check counts using DEAD filters;
* Need to check if PLAYERS are listed in alphabetical order;

![Screenshot (53)](https://github.com/AlexandreBartie/CLOUDWALK-Challenge-ParserLog/assets/56951490/3670f544-a714-4f4e-9639-e4effec80b56)

## CauseDeathTest (EXTRA)

> The purpose of these test cases is create fake files that simulate different scenarios of the same kind of log and validate if the system knows to manager this variations when PLAYER dead by specific cause.

* Need to check counts using CAUSE filters;
* Need to check if CAUSES are listed in alphabetical order;
* Need to check if CAUSES are listed in ranking order; (EXTRA)

and different scenarios:

* Need to works in WorldKill logs;
* Need to works in PlayerKill logs;

![Screenshot (54)](https://github.com/AlexandreBartie/CLOUDWALK-Challenge-ParserLog/assets/56951490/e6e0d795-62cd-445c-810b-c974f6255966)

## SessionOneViewTest 

> The purpose of these test cases is to use a single session of an available real file and validate that the system knows how to manage these variations when PLAYERS kill and die.

* Need to check counts using several filters;
* Need to check if PLAYERS are listed in alphabetical order;
* Need to check if PLAYERS are listed by RANKING of Kills Score;
* Need to check if CAUSES of DEATH are listed by RANKING of count;

![Screenshot (55)](https://github.com/AlexandreBartie/CLOUDWALK-Challenge-ParserLog/assets/56951490/87ed6413-18af-481f-bbf1-b55ebdb66a9e)

## SessionFullViewTest 

> The purpose of these test cases is to use a FULL real file and validate that the system knows how to manage these variations when PLAYERS kill and die.

* Need to check counts using several filters;
* Need to check if PLAYERS are listed in alphabetical order;
* Need to check if PLAYERS are listed by RANKING of Kills Score;
* Need to check if CAUSES of DEATH are listed by RANKING of count;

and different scenarios:

* Need to works in different sessions;

![Screenshot (57)](https://github.com/AlexandreBartie/CLOUDWALK-Challenge-ParserLog/assets/56951490/d318d7d3-cd67-4df4-a45b-155221c2f392)

