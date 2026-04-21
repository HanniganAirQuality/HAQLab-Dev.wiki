# Standardized Code Headers
## Main Script Header 
```cpp
/******************************************************************************* 
 * @project {Overall project} 
 *
 * @file    {File name}
 * @brief   {Give quick description of the script purposes}
 * 
 * @version {V1.1.1}
 * 
 * @cite    {Add links and citations}
 * 
 * @author  {Author of the major version of the script}
 * @editor  {Minor version editor}
 * @date    {Date of Authorship}
 * @log     {Logged change #1}
 *          {Logged change #2}
 * ******************************************************************************/
```

## Secondary Header
```cpp
/*******************************************************************************
 * @file    {File name}
 * @brief   {Give quick description of the script purposes}
 * 
 * @cite    {Add links and citations}
 * 
 * @author  {Author of the major version of the script}
 * @editor  {Minor version editor}
 * @date    {Date of Authorship}
 * @log     {Logged change #1}
 *          {Logged change #2}
 * ******************************************************************************/
```
# File Naming for POD Firmware
This is something that has caused incredible difficulties for me while we’ve seen such frequent turnover. It makes it easy to lose track of important components, it makes it nearly impossible to have version control, removes any citations and doesn’t document the author of firmware (makes it hard to ask for help).
The following is our new procedure:
1. **Rename .ino file with version number (NOT JUST THE FOLDER)** because otherwise, having multiple saves becomes chaotic very quickly. This also is for the sake of the researchers’ logs for later data analysis.
2. **Update the header file any time you publish a version update.** This will make sure that  researchers are able to tell the formatting of the TXT files will be based on the version that they’ve uploaded to their PODs. 
3. **Update the title block in all .ino, .h & .cpp files when you make ANY changes.** The templates for this are included in the section above 

<p align="center"><img src="https://github.com/HanniganAirQuality/HAQLab-Dev/blob/main/Photos/ArduinoStandardProcedure.png" width="600">

# Requirements for README
You must always include the following sections!
## Update Tracker
Add a new row to the table every time an update is made, name the version with an accurate summary name
``` md
# Update Tracker
Thanks to Izzy for this suggestion! Here we will be tracking each version of the firmware.
| Version       | "Named" Ver.   | Pilot         | Date               | Description & Purpose                		|
| ------------- | -------------- | ------------- | -------------      | ----------------------------------------------- |
| Vx.x.x     	| Initial Upload | NAME          | DATE               | Moving documents to central git		     	|
```
## Feature Request
All that's required here is a list of the features we have heard requested from users. You don't have to write anything, just include the section!

