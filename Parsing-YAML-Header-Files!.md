# YAML Header Files!
All of our monitors now have a .YAML that tracks all header & metadata changes for all versions of the published firmware. There is nuance to parsing the dataset, and hopefully this will help!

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
# Filter for data after 3pm on March 27, 2026
mask = SPODD2_TXT['DateTime'] > '2026-03-27 15:00:00'

plt.figure(figsize=(12,6))
plt.plot(SPODD2_TXT[mask]['DateTime'], SPODD2_TXT[mask]['Fig1'], color='darkolivegreen')
plt.plot(SPODD2_TXT[mask]['DateTime'], SPODD2_TXT[mask]['Fig2'], color='darkgreen')
plt.xlabel('Date/Time')
plt.ylabel('Fig')
plt.grid(True)
plt.xticks(rotation=45)
plt.tight_layout()
plt.show()
```