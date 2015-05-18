Building the MUD takes some finesse at the moment because it's using so many pre-release tools.

## Visual Studio 2015

You will need to install Visual Studio 2015 for this project. As of right now the latest free version is available here: https://www.visualstudio.com/en-us/downloads/visual-studio-2015-downloads-vs.aspx

We are using the "community Edition RC", and will continue using the Community Edition when the full version is released. The CE will be free, and the idea behind this project is to utilize free tools. 

## SQL Server

We use MS SQL Server for the persistence back-end. Any version (2005 or later) should technically work, but we are using SQL Server 2014 Express, once again, a free tool available here: https://www.microsoft.com/en-us/server-cloud/products/sql-server-editions/sql-server-express.aspx

## Nuget Server

We are utilizing some prerelease Roslyn scripting libraries, which are only available from a private Nuget server. In order to run the project you must add this URL to your Nuget package manager: https://www.myget.org/F/roslyn-nightly/


Once you have all of these, you should be able to open the .sln file in Visual Studio and build it.