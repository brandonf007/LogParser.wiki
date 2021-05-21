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
The purpose of the LogParser application is to read a log file line for line and report back on the IP Addresses and URLs that it comes across per line, by the default behaviour will display the following to the console.
* The number of unique IP addresses
* The top 3 most visited URLs
* The top 3 most active IP addresses

This default behaviour can be updated through passing additional flags to the Console application as well as updating the values found in the App.config file.

The App.config file contains additional parameters that the user is allowed to update and in doing so will alter the default behaviour of the application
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
The default regular expression passed as shown below, should it not suffice you can update it accordingly you will just need to ensure that the Regular Expression you are providing has only two Capturing Groups the first to capture IP Address, and the second to capture URL in a given line, the below is an example of this.
```cmd
LogParser.exe -f filepath/filename.log -r "(^(?:[0-9]{1,3}\.){3}[0-9]{1,3})(?:.+)(?:""{1}(?:GET|HEAD|POST|PUT|DELETE|CONNECT|OPTIONS|TRACE){1}\s{1}(.+)\s{1}(?:HTTP/1.1|HTTP/1.0|HTTP/2|HTTP/3){1}""{1})(?:.+$)"
```

## Unit Tests
Unit tests have been included in the project, and provided you don't change the layout of the various files should be something that you can just right click on LogParser.UnitTest and click on the "Run Tests" selection and it should run all of them without an issue.
1. 5 Unit Tests - this tests the individual classes that make up the LogParser application to ensure that they are performing as expected
2. 1 Integration Test - this runs two separate example log files and runs them according to how the LogParser program would run them, it also ensures that the output of the runs are as expected.

NOTE: If the LogParser.UnitTest fails to build and complains about references, ensure that you build LogParser project first, following that you should be able to build the LogParser.UnitTest project, if it still complains about references you may need to remove the existing reference to LogParser under assemblies and readd that reference by right clicking on LogParser.UnitTest->Add->Project Reference and select the the LogParser.dll you built in the first step.

# Last but not least, have fun changing it as you see fit and hopefully it serves someone well.