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

## POD_HeaderLog.yaml Header
``` yaml
# ==============================================================================
# {POD} Header Log
# ==============================================================================
# description: This document logs header changes across versions for certain monitors
# author: {NAME}
# date: {DATE}
# ==============================================================================
# STRUCTURE NOTES:
#   Each version entry contains:
#     - date:             when this version was introduced
#     - changelog:        what changed from the previous version
#     - microcontroller:  (LPOD only) went through different versions, although B404x was only ever deployed in field
#     - SD_fileinfo:      SD file naming convention & type (.TXT or .CSV)
#     - SD:               column definitions for SD-logged columns (write order preserved)
#     - Cell:             (wireless only) column definitions for cellular-published columns (write order preserved)
#     - Serial:           (YPOD only) tells us order of Serial-printed dataset
#
#   Each header has:
#     - unit:        (required) physical or encoded unit of the value
#     - dtype:       (required) C/embedded data type as logged by firmware
#     - format:      (optional) format string, used where encoding is non-obvious
#     - sensor:      (optional) sensor IC that produced the reading
#     - adc:         (optional) ADC used for digitization, if applicable
#     - adc_mode:    (optional) single-ended or differential with channel notation
#     - description: (optional) plain-language notes for analysts and developers
#
#   Naming convention:
#     - Full words preferred over abbreviations (Temperature not T, Pressure not P)
#     - Sensor-prefixed where multiple sensors report the same measurand (MiCS2611_Ozone, MQ131_Ozone)
#     - Casing: PascalCase for compound names, sensor model names preserved as-is
# ==============================================================================
```
# Before Uploading POD Firmware
This is something that has caused incredible difficulties for me while we’ve seen such frequent turnover. It makes it easy to lose track of important components, it makes it nearly impossible to have version control, removes any citations and doesn’t document the author of firmware (makes it hard to ask for help).
1. **Rename .ino file with version number (NOT JUST THE FOLDER)** because otherwise, having multiple saves becomes chaotic very quickly. This also is for the sake of the researchers’ logs for later data analysis.
2. **Update the title block in all .ino, .h & .cpp files when you make ANY changes.** The templates for this are included in the section above 
3. **Update the YAML file** in line with the previous version's formatting, expanded accordingly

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

# POD_HeaderLog.yaml Metadata
For copy-pasting, this is generally how our version numbering would start out:
``` yaml
POD_Vx_x_x:
  date: YYYY-MM-dd
  changelog: Logged firmware changes 
    How headers changed to this version (or not)
  SD_fileinfo:  
    FileName: PODID_YYYY_MM_dd #this is our most common format
    FileType: .CSV #or .TXT, please specify
```