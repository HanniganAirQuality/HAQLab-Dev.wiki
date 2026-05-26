# YAML Header Files!
All of our monitors now have a .YAML that tracks all header & metadata changes for all versions of the published firmware. There is nuance to parsing the dataset, and hopefully this will help!

This means that we have intros to structure, but also code for Python (Jupyter Notebook), MATLAB & R Studio. Required libraries/extensions are included

## YAML Metadata
Under each POD Version output, there will be the following metadata:
``` yaml
POD_Vx_x_x:
  date: YYYY-MM-dd
  changelog: Logged firmware changes 
    How headers changed to this version (or not)
  SD_fileinfo:  
    FileName: PODID_YYYY_MM_dd #this is our most common format
    FileType: .CSV #or .TXT, please specify 
```
## YAML Headers
To call headers, make sure that you're calling the specific output that you are using. In the case of most research work, that will be under the POD_Vx_x_x > SD or POD_Vx_x_x > Cell. If you are using our YPOD, with embedded calibrations & live visualization, that will include our Serial, Serial_Calibrate & SD_Calibrate calls!

# Importing & Applying a YAML Header Scheme!
## Python (Jupyter Notebook)
The following example is built from code snippets that I used to look at files from different XPOD versions in Jupyter Notebook on VS Code. 
### Recommended imports
``` Python 
import yaml
import pandas as pd
from pathlib import Path
import glob, os
```
### Example XPOD Data Import
``` Python
# Change the path address to where you've placed your YAML file!
X_HeaderPath = Path(r"C:\Users\percy\Documents\Github\Collected YAMLs & MDs\XPOD_HeaderLog.yaml")

# Open header path & "safe_load" file (USE SAFE_LOAD!!!! DO NOT USE LOAD!!!!)
with open(X_HeaderPath, "r") as f:
    X_Headers = yaml.safe_load(f)

# Specify relevant headers used for renaming monitors' headers/column names
X_Header_322 = list(X_Headers["XPOD_V3_2_2"]["SD"].keys())
X_Header_411 = list(X_Headers["XPOD_V4_1_1"]["SD"].keys())

# Metadata from versioning - optional, but tells us which filetype we are looking for
X_FileType_322 = X_Headers["XPOD_V3_2_2"]["SD_fileinfo"]["FileType"]
X_FileType_411 = X_Headers["XPOD_V4_1_1"]["SD_fileinfo"]["FileType"]

# Allows us to pull all CSV or TXT files to import for each version 
#      (in this case, this is how I split versions, in other cases, you will have to note which is which)
Grab_X322 = "*" + X_FileType_322
Grab_X411 = "*" + X_FileType_411

# If you also need the naming convention for the file, you could import this metadata as well: 
X_FileName_322 = X_Headers["XPOD_V3_2_2"]["SD_fileinfo"]["FileName"]
X_FileName_411 = X_Headers["XPOD_V4_1_1"]["SD_fileinfo"]["FileName"]

# Change the path address to where you've placed your data files!
folder = r"C:\Users\percy\Documents\Python\Testing-DataImport_PYTHON"
# This function will create a list of all the files of each convention
all_CSV_files = glob.glob(os.path.join(folder, Grab_X322))
all_TXT_files = glob.glob(os.path.join(folder, Grab_X411))

# Import 4.1.1 scripts! I would recommend this convention specifically so it splits columns correctly 
SPODD2_CSV = pd.concat(
    [pd.read_csv(f, index_col=False,header=None, names=X_Header_411, sep=",", engine="python") for f in all_CSV_files],
    ignore_index=True
)
# Formats datetime as actual datetime variable, not just string
SPODD2_CSV['DateTime'] = pd.to_datetime(SPODD2_CSV['DateTime'])

#  Import 3.2.2 scripts! I would recommend this convention specifically so it splits columns correctly 
SPODD2_TXT = pd.concat(
    [pd.read_csv(f, index_col=False,header=None, names=X_Header_322, sep=",", engine="python") for f in all_TXT_files],
    ignore_index=True
)
# Formats datetime as actual datetime variable, not just string
SPODD2_TXT['DateTime'] = pd.to_datetime(SPODD2_TXT['DateTime'])
```
### Indexing File Variables 
Here's an example of what it looks like to index to certain headers using this convention.

``` Python
plt.figure(figsize=(12,6))
plt.plot(SPODD2_TXT['DateTime'], SPODD2_TXT['Fig1'], color='darkolivegreen')
plt.plot(SPODD2_TXT['DateTime'], SPODD2_TXT['Fig2'], color='darkgreen')
plt.xlabel('Date/Time')
plt.ylabel('Fig')
plt.grid(True)
plt.xticks(rotation=45)
plt.tight_layout()
plt.show()
```
## MATLAB
### Required Add-Ons 
You will need MATLAB's YAML library. This is a link to the MATLAB File Exchange (https://www.mathworks.com/matlabcentral/fileexchange/106765-yaml/), but I would install it using "Add-Ons". 

### Example XPOD Data Import
``` MATLAB
% Load YAML file
X_HeaderPath = "C:\Users\percy\Documents\Github\Collected YAMLs & MDs\XPOD_HeaderLog.yaml";
X_Headers = yaml.loadFile(X_HeaderPath);

% Extract relevant headers (YAML library returns structs)
X_Header_322 = fieldnames(X_Headers.X_Standard.XPOD_V3_2_2.SD);
X_Header_411 = fieldnames(X_Headers.X_Standard.XPOD_V4_1_1.SD);

% Get file type metadata
X_FileType_322 = X_Headers.X_Standard.XPOD_V3_2_2.SD_fileinfo.FileType;
X_FileType_411 = X_Headers.X_Standard.XPOD_V4_1_1.SD_fileinfo.FileType;

% Create glob patterns
Grab_X322 = "*" + X_FileType_322;
Grab_X411 = "*" + X_FileType_411;

% Optional: Get Datetime Format
X_FileName_322 = (X_Headers.X_Standard.XPOD_V3_2_2.SD_fileinfo.FileName)';
X_FileName_411 = (X_Headers.X_Standard.XPOD_V4_1_1.SD_fileinfo.FileName)';
% Optional: Get file naming conventions
X_DateTime_322 = (X_Headers.X_Standard.XPOD_V3_2_2.SD.DateTime.format);
X_DateTime_411 = (X_Headers.X_Standard.XPOD_V4_1_1.SD.DateTime.format);

% Set folder path
folder = "C:\Users\percy\Documents\Python\Testing-DataImport_PYTHON";

% Get all matching files
all_TXT_files = dir(fullfile(folder, Grab_X322));
all_CSV_files = dir(fullfile(folder, Grab_X411));

% Import 4.1.1 (CSV) files
SPODD2_CSV = table();
for i = 1:length(all_CSV_files)
    filepath = fullfile(all_CSV_files(i).folder, all_CSV_files(i).name);
    temp = readtable(filepath, 'FileType', 'text', 'Delimiter', ',', ...
                     'ReadVariableNames', false);
    SPODD2_CSV = [SPODD2_CSV; temp];
end

SPODD2_CSV.Properties.VariableNames = X_Header_411;

% Import 3.2.2 (TXT) files
SPODD2_TXT = table();
for i = 1:length(all_TXT_files)
    filepath = fullfile(all_TXT_files(i).folder, all_TXT_files(i).name);
    temp = readtable(filepath, 'FileType', 'text', 'Delimiter', ',', ...
                     'ReadVariableNames', false);
    SPODD2_TXT = [SPODD2_TXT; temp];
end

SPODD2_TXT.Properties.VariableNames = X_Header_322;
```
## R Studio (RGui)
I am just learning R, so heads-up I have literally no clue if this is good workflow! Sorry if not!!
### Recommended libraries
``` R 
library(yaml)
library(dplyr)
library(tidyr)
```
### Example XPOD Data Import
``` R
# Change the path address to where you've placed your YAML file!
X_HeaderPath <- "C:/Users/percy/Documents/Github/Collected YAMLs & MDs/XPOD_HeaderLog.yaml"

# Open header path & load file (yaml package handles safe loading by default)
X_Headers <- read_yaml(X_HeaderPath)

# Specify relevant headers used for renaming monitors' headers/column names
X_Header_322 <- names(X_Headers$X_Standard$XPOD_V3_2_2$SD)
X_Header_411 <- names(X_Headers$X_Standard$XPOD_V4_1_1$SD)

# Metadata from versioning - optional, but tells us which filetype we are looking for
X_FileType_322 <- X_Headers$X_Standard$XPOD_V3_2_2$SD_fileinfo$FileType
X_FileType_411 <- X_Headers$X_Standard$XPOD_V4_1_1$SD_fileinfo$FileType

# Allows us to pull all CSV or TXT files to import for each version
Grab_X322 <- paste0("*", X_FileType_322)
Grab_X411 <- paste0("*", X_FileType_411)

# If you also need the naming convention for the file
X_FileName_322 <- X_Headers$X_Standard$XPOD_V3_2_2$SD_fileinfo$FileName
X_FileName_411 <- X_Headers$X_Standard$XPOD_V4_1_1$SD_fileinfo$FileName

# Change the path address to where you've placed your data files!
folder <- "C:/Users/percy/Documents/Python/Testing-DataImport_PYTHON"

# Get list of all files matching each pattern
all_CSV_files <- list.files(folder, pattern = Grab_X411, ignore.case = TRUE, full.names = TRUE)
all_TXT_files <- list.files(folder, pattern = Grab_X322, ignore.case = TRUE, full.names = TRUE)

# Import 4.1.1 files (CSV)
n_411 = length(X_Header_411)
SPODD2_CSV <- do.call(rbind, lapply(all_CSV_files, function(f) {
	df <- read.csv(f, header = FALSE, sep = ",", fill = TRUE)
	df <- df[, 1:n_411]
	names(df) <- X_Header_411
	df
}))	

# Import 3.2.2 files (TXT)
n_322 = length(X_Header_322)
SPODD2_TXT <- do.call(rbind, lapply(all_TXT_files, function(f) {
	df <- read.csv(f, header = FALSE, sep = ",", fill = TRUE)
	df <- df[, 1:n_322]
	names(df) <- X_Header_322
	df
}))	

# Fix DateTime Formatting!
# Get formats from YAML
X_DateTime_Format_411 <- X_Headers$X_Standard$XPOD_V4_1_1$SD$DateTime$format
X_DateTime_Format_322 <- X_Headers$X_Standard$XPOD_V3_2_2$SD$DateTime$format

# Convert Python format to R format (YYYY -> %Y, MM -> %m, etc.)
X_DateTime_Format_411 <- gsub("YYYY", "%Y", gsub("MM", "%m", gsub("dd", "%d", gsub("hh", "%H", gsub("mm", "%M", gsub("ss", "%S", X_DateTime_Format_411))))))
X_DateTime_Format_322 <- gsub("YYYY", "%Y", gsub("MM", "%m", gsub("dd", "%d", gsub("hh", "%H", gsub("mm", "%M", gsub("ss", "%S", X_DateTime_Format_322))))))

# Now use them
SPODD2_CSV$DateTime <- as.POSIXct(SPODD2_CSV$DateTime, format = X_DateTime_Format_411)
SPODD2_TXT$DateTime <- as.POSIXct(SPODD2_TXT$DateTime, format = X_DateTime_Format_322)
```
