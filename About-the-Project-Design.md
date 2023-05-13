The project has several folders where classes were grouped by affinity.

> Yes. There really are many classes, but the idea is to create classes with single responsibility based on good design practices.

## Parser:
> Responsible for importing files, environment settings, session logs, defining what data needs to be shown in the output.

## Parser.Core.Regex:
> Responsible for applying the patterns and parameters that will be extracted during the parser process.

## Parser.Core.Log:
> Responsible for defining the identity of each log and extracting the correct data parameters.

## Parser.Data.Panel:
> Responsible for defining the [views](https://github.com/AlexandreBartie/CLOUDWALK-Challenge-ParserLog/wiki/About-the-Parser-Views) panel, getting and formatting data, and reusing information from MATCH views.

## Parser.Data.View:
> Responsible for organizing [views](https://github.com/AlexandreBartie/CLOUDWALK-Challenge-ParserLog/wiki/About-the-Parser-Views) and grouping data by log types.

## Parser.Data.List:
> Responsible for management classes that need to be collected.

## Parser.Lib:
> Responsible for applying generic function and leaving the code as clean as possible.

## Parser.Unit:
> Responsible for validating Parser resource behaviors using [Unit Test](https://github.com/AlexandreBartie/CLOUDWALK-Challenge-ParserLog/wiki/About-Unit-Testing) process by invoking class methods and comparing results to expected values.