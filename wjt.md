# Temporal WJ 
## How to 
We use Temporal quantities approach - Downloaded Python files from GitHub Nets ([more about it](https://github.com/bavla/SocNet/wiki/SetUp)) 

Open Python (3.6 or 3.7) - IDLE file.  
```
Python 3.7.0 (v3.7.0:1bf9cc5093, Jun 27 2018, 04:59:51) [MSC v.1914 64 bit (AMD64)] on win32
Type "copyright", "credits" or "license()" for more information.
>>> 
```
Then File -- Open -- choose `start.py` - Run module
```
==== RESTART: C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Green IT\WK\start.py ====
>>> 
```
## Files preparation 
We use `WJr.net`and `DC1.clu`.  
WJr network should be simplified: line values = 1.
(!) Be sure that these are saved without BOM, do not have [] characters (replace them with empty space), and saved in .net and .clu formats.  

###############################      
We (might) need to remove 18170. *****    
WJr (22306)      
```
2-Mode Network: Rows=18169, Cols=4137
```
DC1.clu (18169)     

`WJsr.net` (22305 nodes) 

It turned out there are cases when works are connected to several journals (as the work can be connected to ***** and journal). They even did not disappear when we remove ***** (because the work is connected to journal which is written in a different way). 
```
==============================================================================
53. Output Degree Partition of N4 (22306)
==============================================================================
Dimension: 22306
The lowest value:  0
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      4137   18.5466      4137   18.5466 *****
         1     17975   80.5837     22112   99.1303 HILL_M(2018)34:71
         2       194    0.8697     22306  100.0000 COLLINS_K(2006)4:67
 ----------------------------------------------------------------
       Sum     22306  100.0000
```
```
==============================================================================
54. Output Degree Partition of N48 (22305)
==============================================================================
Dimension: 22305
The lowest value:  0
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      4439   19.9014      4439   19.9014 DENZIN_N(1978):
         1     17850   80.0269     22289   99.9283 HILL_M(2018)34:71
         2        16    0.0717     22305  100.0000 BERG_C(2016)40:310
 ----------------------------------------------------------------
       Sum     22305  100.0000
```

###############################       
But then I thought that probaby we do not need to remove ***** - they can show the number of books published. 

## Analysis 
In the directory we need to provide `WJr.net`and `DC1.clu`. 
`start.py` - open with IDLE - Run module    
```
Python 3.6.6 (v3.6.6:4cf1f54eb7, Jun 27 2018, 03:37:03) [MSC v.1900 64 bit (AMD64)] on win32
Type "copyright", "credits" or "license()" for more information.
>>> 
 RESTART: C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Mixed methods\Analysis\Journals\Temporal\start.py 
>>> 
```
Prepare `MakeTime.py`
```
cdir = 'C:/Mail.Ru Cloud/ANR HSE/ANR Projects/Mixed methods/Analysis/Journals/Temporal/Charts'
ddir = "C:/Mail.Ru Cloud/ANR HSE/ANR Projects/Mixed methods/Analysis/Journals/Temporal"
wdir = "C:/Mail.Ru Cloud/ANR HSE/ANR Projects/Mixed methods/Analysis/Journals/Temporal"
gdir = 'C:/Nets'
import sys, os, re, datetime, json
sys.path = [gdir]+sys.path; os.chdir(wdir)
from TQ import *
from Nets import Network as N
net = ddir+"/WJr.net"
clu = ddir+"/DC1.clu"
t1 = datetime.datetime.now(); print("started: ",t1.ctime(),"\n")
WKc = N.twoMode2netJSON(clu,net,'WJcum.json',instant=False)
t2 = datetime.datetime.now(); print("\nconverted to cumulative TN: ",t2.ctime(),"\ntime used: ", t2-t1)
WKi = N.twoMode2netJSON(clu,net,'WJins.json',instant=True)
t3 = datetime.datetime.now(); print("\nconverted to instantaneous TN: ",t3.ctime(),"\ntime used: ", t3-t2)
```
In `start.py`: File - Open file - `MakeTime.py` - Run module    
```
>>> 
 RESTART: C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Mixed methods\Analysis\Journals\Temporal\MakeTimeWJ.py 
started:  Tue Aug 13 16:51:25 2019 


converted to cumulative TN:  Tue Aug 13 16:51:41 2019 
time used:  0:00:15.285279

converted to instantaneous TN:  Tue Aug 13 16:51:55 2019 
time used:  0:00:14.895942
>>> 
```
We created `WJcum.json` and `WJins.json`.    

## Analysis 


