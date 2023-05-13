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

> The objective of these test cases is create fake files that simulate different scenarios of the same kind of log and validate if the system knows to manager this variations when WORLD kill PLAYER.

* Need to check counts using PLAYER filters;
* Need to check if PLAYERS are listed in alphabetical order;

![Screenshot (52)](https://github.com/AlexandreBartie/CLOUDWALK-Challenge-ParserLog/assets/56951490/aa454be0-515e-4451-b864-239080e6db88)

## CreatureViewTest 

> The objective of these test cases is create fake files that simulate different scenarios of the same kind of log and validate if the system knows to manager this variations when CREATURES are affected.

* Need to check totals and counts using several filters;
* Need to check if creatures are listed in alphabetical order;

and different scenarios:

* Need to works in CreatureHealedPower logs;
* Need to works in CreatureLostPower logs;

![Screenshot (44)](https://user-images.githubusercontent.com/56951490/237010056-bca1a57e-f89a-4d28-9ec2-aef4637ea3a7.png)

## LootedViewTest 

> The objective of these test cases is create fake files that simulate different scenarios of the same kind of log and validate if the system knows to manager this variations when LOOT items happen.

* Need to check totals and counts using several filters;
* Need to check if items are listed in alphabetical order;
* Need to check if items are listed using plural names;
* Need to check if items are add 1 when not informed;
* Need to check if items are ignored when informed NOTHING;

and different scenarios:

* Need to works in PlayerLootedByCreature logs;

![Screenshot (45)](https://user-images.githubusercontent.com/56951490/237016549-9f68dabb-b731-4c65-9803-8f0e44fdd3a8.png)

## SpotlightViewTest (Extra)

> The objective of these test cases is create fake files that simulate different scenarios of the same kind of log and validate if the system knows to manager this variations when CREATURES selected by SPOTLIGHT are affected.

* Need to show only creatures match with wildcard informed;
* Need to check if items are listed in alphabetical order;
* Need to check totals for each creature listed;

reading different scenarios:

* Need to works in CreatureHealedPower logs;
* Need to works in CreatureLostPower logs;
* Need to works in PlayerLostPowerByCreature logs;

![Screenshot (46)](https://user-images.githubusercontent.com/56951490/237024301-688b8467-1236-4a6a-84bc-ce85512322e9.png)
