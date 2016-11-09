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
## 3. Queue Handler Part

