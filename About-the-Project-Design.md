The project has several folders where classes were grouped by affinity.

> Yes. There really are many classes, but the idea is to create classes with single responsibility based on good design practices.

## Parser:
> Responsible for importing files, environment settings, session logs and defining what data needs to be shown in the output.

## Parser.Core.Regex:
> Responsible for applying the patterns and parameters that will be extracted during the parser process.

## Parser.Core.Log:
> Responsible for defining the identity of each log and extracting the correct data parameters.

## Parser.Data.Model:
> Responsible for defining views structure and reusing information.

## Parser.Data.View:
> Responsible for organizing views and grouping data by log types.

## Parser.Data.Format:
> Responsible for formatting the output data, extracting information from the views created during the parser process.

## Parser.Data.Group:
> Responsible for grouping data from [views](https://github.com/AlexandreBartie/BLEU-Challenge-ParserLog/wiki/About-the-Parser-Views) that need to be detailed.

## Parser.Data.List:
> Responsible for management classes that need to be detailed.

## Parser.Lib:
> Responsible for applying generic function and leaving the code as clean as possible.

## Parser.Unit:
> Responsible for validating Parser resource behaviors using [Unit Test](https://github.com/AlexandreBartie/BLEU-Challenge-ParserLog/wiki/About-Unit-Testing) process by invoking class methods and comparing results to expected values.