# FireIQ-DualViz - Example ReadMe
NOTE: YOU MUST ALWAYS INCLUDE THE UPDATE TRACKER!!!

# For PBL Students
## Logistics Notes
The only approved version is V7.1.0 for student use as of 03/25/2026

**Note: PM signals will be delayed by 1-2 minutes. This is because of the firmware of the YPOD which has a timeout for the communication line of the PMS5003. NO OTHER SENSORS DO THIS. YES WE DO KNOW ABOUT IT (thank you Julia) & YES WE ARE TRYING TO FIX IT**

## Setting Up
1. Run serialportlist in Command Window w/ nothing plugged in
2. Run serialportlist with 1st POD plugged in  
3. Under USER SETTINGS, change port1 to be that port#
4. Under FIGURES, change "YPODP1" to 1st POD's PODID
5. Run serialportlist with 2nd POD plugged in 
6. Under USER SETTINGS, change port2 to be the new port#
7. Under FIGURES, change "YPODP2" to 2nd POD's PODID
8. Under Editor menu, press Run (DO NOT CTRL+ENTER IT WILL FREAK OUT)

## Closing Out
1. Press the x-out of each figure (DO NOT RUN CLOSE ALL IT WILL KEEP POPPING UP, EVIL STYLE)
2. Now run close all & clear in command window

# For HAQ Development Team 
## YPOD Firmware Requirements
See version tracking here: https://github.com/HanniganAirQuality/YPOD 
- For re-upload of firmware you must use YPOD_V3.5.1 and above 
- You will have substantial PM signal delay without V4.0.2 of YPOD software, but it's only slightly better...

## Update Tracker
Thanks to Izzy for this suggestion! Here we will be tracking each version of the firmware.
| Version       | "Named" Ver.   | Pilot         | Date               | Description & Purpose                		|
| ------------- | -------------- | ------------- | -------------      | ----------------------------------------------- |
| V7.1.0      	| Initial Upload | Percy         | Mar 25, 2026       | Moving documents to central git		     	|

## Request & Future Work Log
These are updates we are currently planning, but as you can see from the version number, this took forever to get working. Please have patience while we work on fixing a ton of stuff.
-  Fix x-axis labeling & numbering
-  Make plots not ugly???
-  Fix y-axis labeling & numbering
-  Can we interact with the datapoints? We could do that on previous version?? Is the plotTimer at fault?? Evil.
-  Add temperature gauge if possible & hopefully RH gauge??
-  Add custom plotting templates
-  Fixing PM delay - problem with YPOD firmware, not with viz software.
