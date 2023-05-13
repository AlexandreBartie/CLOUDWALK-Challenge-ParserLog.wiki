# Setting FileFolder

> It is possible to define in which FOLDER the log file will be located to be opened and processed, but not by external parameter.

* _In debug mode, the default folder is a hardcode string._

* _In production mode, the default folder is the executable path._

## public class ParserSettingsData

    private string _fileFolder = "";

    public void SetFileFolder(string path)
    {
        _fileFolder = path;
    }

    public string GetFileFolder()
    {
        if (_fileFolder == "")
        {
        #if DEBUG
                    _fileFolder = "C:/DEVOPS/CHALLENGE/CLOUDWALK/Challenge-ParserLog/file/";
        #else
                    _fileFolder = AppDomain.CurrentDomain.BaseDirectory;
        #endif
        }
        return _fileFolder;
    }


# Setting fileName

> It is possible to define which file log will be opened and have its data extracted and organized.

> It is possible to define which creatures will be shown in a separate report. This feature was included in the extra challenge.

    public void Run(string fileName, string creatureRules)
    {

        // Set rules for spotlight creatures
        parser.SetSpotlight(creatureRules);

        // Set file will be opened file will be opened
        if (parser.LoadFile(fileName))
        {
            Console.WriteLine(parser.txt);
        }
        else
            Environment.Exit(-1);
    }

# Setting show or hide views 

> It is possible to define which views will be shown in the data output:

    public StartApp()
    {
        parser.show.PlayerStatistics = false;
        parser.show.CreatureStatistics = false;
        parser.show.LootedItems = false;
        parser.show.CreatureSpotlight = true; // Extra Challenge
    }
