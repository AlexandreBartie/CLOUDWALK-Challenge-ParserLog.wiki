> Extra Features:

This challenge previews extra features as described below.

* `Generate a report of deaths grouped by death cause for each match.`
* `List score player in order by RANKING of Kills Score. (added by me)`

These two features have been implemented but affected the different way of the output views. 

## Total damage taken by unknown origins

In the Player View was added a row that shows exactly the damage by unknown origins in the same moment where shows the total damage and total damage by creatures.

![Screenshot (59) - Copy](https://github.com/AlexandreBartie/CLOUDWALK-Challenge-ParserLog/assets/56951490/88a0eed9-6740-4bce-a60c-fded189d2e89)

## Total health of Black Knight creature

> _The correct way to calculate the creature's health was not explicitly described in the document._

Normally, I would ask to improve the description about this feature, but because it is a challenge, I thought it better to show the amount of health lost and the damage done by the creature to the player during battles.

It's not a good idea to think that if the creature damages a player by 100 points, this creature will gain the same health points.

> _So the best approach is to get the basic information and not get ahead in calculating the creature's health._

![Screenshot (59)](https://github.com/AlexandreBartie/CLOUDWALK-Challenge-ParserLog/assets/56951490/952119f1-ebbf-4b5d-b8a5-0ad27bb4bbb0)

### How setting Black Knight in Spotlight

> In the debug mode it is possible to put a wildcard *Knight*

    {
        var app = new StartApp();
        app.Run("Session-Full.txt", "*Knight*");
    }

> In the production mode the second parameter (optional) defines the Spotlight 

`Parserlog "Session-Full.txt" *Knight*,cyclops*"`

> This is part of the code that checks the amount of arguments

        if (args.Length == 0)
        {
            Console.WriteLine("Please, add a file name as a parameter.");
            Console.WriteLine(" -The file needs to be in the same path of the executable.");
            Console.WriteLine(" -Use a second optional parameter to focus data of creatures!");
            Console.WriteLine("");
            Console.WriteLine("""** Sintaxe: Parserlog {FileName} {Creatures wildcard}""");
            Console.WriteLine("""** Example: Parserlog "Session-Full.txt" *Knight*,cyclops*""");

            Environment.Exit(-1);
        }
