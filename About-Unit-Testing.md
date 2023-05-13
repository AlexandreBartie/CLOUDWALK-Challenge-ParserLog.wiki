This project has 5 unitTesting classes created to validate different levels of ParserLog functionality. I was applied the Xunit library.

The first test level was created to test log pattern recognition and grouping different data.

The second test level envolving to read fake files and verify it is code grouping correctly data in a unique kind of log.

The third level envolving to use real files and apply filters to validate and separeted in different groups of data.

## RecordLogTest 

> The purpose of these test cases is to verify that the code correctly identifies the type of record and extracts parameters from the data.

* Need to identity "PlayerHealedPower" log;
* Need to identity "PlayerLostPowerByUnknown" log;
* Need to identity "PlayerLostPowerByCreature" log;
* Need to identity "PlayerGainedExperience" log;
* Need to identity "PlayerLootedByCreature" log;
* Need to identity "CreatureLostPower" log;
* Need to identity "CreatureHealedPower" log; ([Extra Feature](https://github.com/AlexandreBartie/BLEU-Challenge-ParserLog/wiki/About-Extra-Challenge))

![Screenshot (34)](https://user-images.githubusercontent.com/56951490/236970565-b9720c0a-6f1d-490f-8402-ba705002f4d7.png)

## GroupDataTest 

> The objective of these test cases is to verify that the system knows how to correctly extract the parameters and sum the values in groups.

* Need to check plural and singular nouns;
* Need to put 1 qty when not informed;
* Need to ignore "Nothing" when informed;

![Screenshot (35)](https://user-images.githubusercontent.com/56951490/236980160-544625e1-9669-4480-83b1-f6bf9f1a5802.png)

## PlayerViewTest 

> The objective of these test cases is create fake files that simulate different scenarios of the same kind of log and validate if the system knows to manager this variations when PLAYERS are affected.

* Need to check totals and counts using several filters;

and different scenarios:

* Need to works in PlayerGainedExperience logs;
* Need to works in PlayerHealedPower logs;
* Need to works in PlayerLostPowerByUnknown logs;
* Need to works in PlayerLostPowerByCreature logs;

![Screenshot (42)](https://user-images.githubusercontent.com/56951490/237007400-60a3745e-9b99-4ba4-adfa-9a466d580ade.png)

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
