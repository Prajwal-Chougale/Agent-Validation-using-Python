# Agent-Validation-using-Python
I made this python script to validate agent coverage from different security tools during 2025.

## Objective
My team was spending lot of time using manually validating each and every devices present in each tools from Rapid7, Crowdstrike, Netskope. It was almost 6 to 8 hours this task used to take and we were doing it for weekly once for each clients and we had 6 clients at that time and it was almost 50 (8 hrs * 6 = 48 hrs) hours a week that said around 6 productive days of an Analyst. And this script reduced the time to hardly 5 mins.

### Skills learned
Python programming language.

### Tools used
Jupyter Notebook, Pandas(library)

### Pre-requisit
I had pulled the data from each tool saved it as xlsx format and they are save i the particular folder as shown below.
```python
inventory_file = r"C:\Prajwal-thisPC\Inventory.xlsx"
r7_file        = r"C:\Prajwal-thisPC\R7.xlsx"
cs_file        = r"C:\Prajwal-thisPC\CS.xlsx"
ns_file        = r"C:\Prajwal-thisPC\NS.xlsx"
```

### End-result:
- Compared devices from each tool named in the column with "Yes" or "No" notations.
- Any new discovered devices in any of the tools respectively.
- Total consolidated output file with the name "Device_Tool_Coverage" with-in 5 mins.

## 🛠️ Technologies Used
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
