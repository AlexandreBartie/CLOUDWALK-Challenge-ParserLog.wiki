> Extra Features:

This challenge previews extra features as described below.

* `Generate a report of deaths grouped by death cause for each match.`
* `List score player in order of is the total damage taken by unknown origins?`

PLAYERS are listed in alphabetical order

These two features have been implemented but affected the different way of the output views. 

## Total damage taken by unknown origins

In the Player View was added a row that shows exactly the damage by unknown origins in the same moment where shows the total damage and total damage by creatures.

![Screenshot (40)](https://user-images.githubusercontent.com/56951490/236994962-19447dd4-a1a3-4b92-913f-bee4850c5ad7.png)

## Total health of Black Knight creature

> _The correct way to calculate the creature's health was not explicitly described in the document._

Normally, I would ask to improve the description about this feature, but because it is a challenge, I thought it better to show the amount of health lost and the damage done by the creature to the player during battles.

It's not a good idea to think that if the creature damages a player by 100 points, this creature will gain the same health points.

> _So the best approach is to get the basic information and not get ahead in calculating the creature's health._

![Screenshot (41)](https://user-images.githubusercontent.com/56951490/237000838-5998b0fe-7b2c-4cb2-b622-6e3a32feaec0.png)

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
