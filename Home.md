Welcome to the LogParser wiki!

## Quick Start Guide
Use the below to get instructions on what flags can be passed to the console application, after you compile the application you will be able to use the following instructions to run the LogParser.exe application
```cmd
LogParser.exe -h
```

The following is the basic way to run the Log Parser, -f flag is a required flag when trying to run the console application
```cmd
LogParser.exe -f filepath/filename.log
```

If the Parser is not returning expected results it runs by using regular expression to read a .log file line for line, the regular expression can be updated by passing an additional flag followed by the updated regular expression, the regular expression is expected to have two capturing groups where the first identifies the IP Address and the second one identifies the URL
```cmd
LogParser.exe -f filepath/filename.log -r "\.*(IPAddress)\.*(URL)\.*"
```
The regular expression provided above is just an example and cannot be used to run the Console Application

Default output of the Console Application is to the console, if you want to write the result in a text file, you will be required to provide the -o flag with an existing directory (the filename defaults to Output.txt - this can be altered in the App.config file refer to the more detailed Guide below)
```cmd
LogParser.exe -f filepath/filename.log -o /filePath/existingDirectory
```

## Detailed Guide
The app.config file contains additional parameters that the user is allowed to update and in doing so will alter the default behaviour of the application
```xml
<!-- This allows you to change the output filename, this still relies on you passing the -o flag to the Console Application but allows you to change the name of the file created-->
<add key="OutputFileName" value="Output.txt"/>
<!-- False will create a new file every time, and true will append to the same file-->
<add key="AppendToOutputFile" value="true"/>
<!-- This will allow you to increase the number of HITS and Occurences to display on output, if this exceeds the number available it will only display what it can-->
<add key="NumberToDisplay" value="3"/>
<!-- Include an ouput for Number of Unique IP Addresses-->
<add key="DisplayUniqueIPs" value="true"/>
<!-- Include an output for Number of Unique URLS-->
<add key="DisplayUniqueURLs" value="false"/>
<!-- SortByKeyAdditionally=true, List<KeyValuePair<string,int>> will be sorted first by int (number of occurrences) and then by string (IP / URL) will provide more consistent output when the number of occurrences are the same-->
<!-- SortByKeyAdditionally=false, List<KeyValuePair<string,int>> will be sorted only by int (number of occurrences)-->
<add key="SortByKeyAdditionally" value="false"/>
```

When a user runs the -h flag
```cmd
LogParser.exe -h
```
This will output the following instructions to the console
```cmd
Here is how you use the console application:
Usage:
        -h, --help[optional]... Use this flag to display the different command line arguments that can be passed to the application

        -o, --output[optional]... Provide the filepath to the Directory you would like to have the output generated as Output.txt, if this is not provided application will only output to console

        -r, --regularExpression[optional]... If Default Regular Expression pattern is not providing the correct output provide updated Regular Expression pattern by passing this flag followed by the pattern

        -f, --filePath... Provide the filepath to the log file you require to analyse

GLHF!
```