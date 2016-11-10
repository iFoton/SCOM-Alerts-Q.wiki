## 1. Management Server Part
### a. Create command notification channel in SCOM Console with parameters:
Parameter | Value
----- | -----
Full path of the command file | C:\Windows\System32\cscript.exe
Command line parameters | **PATH**\AddToQ.vbs "$Data/Context/DataItem/AlertId$" "$MPElement$" %computername% **X**

Where **PATH** is where you place script and **X** is number of resolution state that will seted for alert after sending notification (0-255). 
######You should use this channel for your subscribers and subscribtions.
###b. Create additional resolution state for ignored alerts.
For example I create `Ignored (200)` resolution state.

## 2. SQL Part
### a. Create Data Base
You should create DB for the Queue. In my enviroment I create DB in SCOM Operational DB instance. It good place because the Queue DB gets information from SCOM DB.
### b. Fill DB
You should create tables and views in that DB. Also create two triggers for `AlertsQueue` table.
###### All necessary T-SQL queries placed in sql project.

## 3. Handler Part
### a. Place Handler Script
Choose any server and copy to them `GetFromQ.ps1`, `config.xml`, `template.xsl`.
### b. Setup
Fill `config.xml` with SQL connection string, e-mail adress, and SMTP server.
### c. Scheduling
Create scheduled task for running `GetFromQ.ps1`. 