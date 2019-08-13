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
(!) Charts folder - should include special files (copied from other analysis) 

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
The fact that the work could influence twice, changed the distributions of number of works published per years.    
Thats why I made:    
Binarized outdegree partition [1-*]     
2 mode network - partition into 2 modes     
Selected both    
Partitions - Max   
Operations - Network + Partition - Extract   
The result is (303 cases were deleted): 
```
==============================================================================
Info on 2-Mode Network 51. Extracting N48 according to C58 [1-*] (22002)
==============================================================================
Number of vertices (n): 22002
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 17882              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=17866, Cols=4136
Density [2-Mode] = 0.00024200
Average Degree = 1.62548859
```
Outdegree:   
```
==============================================================================
60. Output Degree Partition of N51 (22002)
==============================================================================
Dimension: 22002
The lowest value:  0
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      4136   18.7983      4136   18.7983 J ASSOC NURSE AIDS C
         1     17850   81.1290     21986   99.9273 HILL_M(2018)34:71
         2        16    0.0727     22002  100.0000 BERG_C(2016)40:310
 ----------------------------------------------------------------
       Sum     22002  100.0000
```
I made a list of 16 nodes which have outdegree = 2: 
```
*Vertices 16
1 "BERG_C(2016)40:310"      610  - deleted link to "2016"
2 "NEWLIN_K(2010)59:A282"   981 19882 (1) 19884 (10) - to shrink ?
3 "KARPF_D(2015)9:1888"     1607 18000 (5) 19938 (6) 
4 "GUPTA_M(2015)8:25987"    1954 19236 (1) 19317 (28) 
5 "APESOA-V_E(2013)28:267"
6 "STEPNEY_P(2011)37:419"
7 "BUCHHOLT_N(2017)49:249"
8 "PACHECO_E(2015)30:725"
9 "DUBEY_R(2015)4:72"
10 "DAL-FARR_R(2013)24:67"
11 "ZILLIOX_S(2017)4:69"
12 "BLEIJENB_N(2013)53:235"
13 "KARAHAN_T(2014)14:2071"
14 "PEREZ-ES_R(2010)34:47"
15 "SOCKOLOW_P(2013)192:939"
16 "SEVKUSIC_S(2009)41:45"
```
I made a subnetwork, looked at the indegree:    
```
      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1        17                     72.0000   GERONTOLOGIST
         2        21                     28.0000   GLOBAL HEALTH ACTION
         3        22                     14.0000   STUD HEALTH TECHNOL
         4        24                     10.0000   DIABETES
         5        31                      8.0000   KURAM UYGUL EGIT BIL
         6        28                      7.0000   ANN ANTHROPL PRACT
         7        25                      6.0000   INT J COMMUN-US
         8        26                      5.0000   EXTR IND SOC
         9        16                      5.0000   J COMMUN
        10        42                      4.0000   ZB INST PEDAGOG ISTR
        11        37                      4.0000   EDUC STUD-UK
        12        27                      2.0000   EDUC STUD
        13        18                      2.0000   ZDM-INT J MATH EDUC
        14        33                      2.0000   HOME HEALTH CARE SER
        15        30                      1.0000   ED SCI THEORY PRACTI
        16        29                      1.0000   J CROSS CULT GERONTOL
        17        39                      1.0000   GERONTOLOGIST S1
        18        40                      1.0000   NUANCES
        19        41                      1.0000   NAPA BULL
        20        38                      1.0000   ZDM-MATH EDUC
        21        23                      1.0000   DIABETES S1
        22        45                      1.0000   GOD
        23        43                      1.0000   EXTRACT IND SOC
        24        20                      1.0000   J CROSS-CULT GERONTO
        25        34                      1.0000   CTR ESTUDIOS DEMOGRA
        26        19                      1.0000   GLOB HEALTH ACTION
        27        44                      1.0000   SUSTAIN PROD CONSUMP
        28        36                      1.0000   MIXED METHODS ED THE
        29        35                      1.0000   SUSTAIN PROD CONSUM
        30        32                      1.0000   ESTUD DEMOGR URBANOS
```
The result is `WJsr+.net` (22002) - Rows=17866, Cols=4136     
Output: 
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      4136   18.7983      4136   18.7983 J ASSOC NURSE AIDS C
         1     17851   81.1335     21987   99.9318 HILL_M(2018)34:71
         2        15    0.0682     22002  100.0000 NEWLIN_K(2010)59:A282
 ----------------------------------------------------------------
       Sum     22002  100.0000
```
I decided not to take into consideration these 15 cases (1 was deleted, as written above).
###############################   
DC1.clu - should be of the same size 
Selected: 
`DC1.clu`  as 1st 
Cinstant partition - 4136 of 1 - as 2nd    
Fuse partitions  
Binarize - 0-2019 
```
==============================================================================
77. Binarized C76 [0-2019] (22305)
==============================================================================
Dimension: 22305
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      4136   18.5429      4136   18.5429     18170
         1     18169   81.4571     22305  100.0000         1
 ----------------------------------------------------------------
       Sum     22305  100.0000
```
DC.clu - 18169


## Analysis 
In the directory we need to provide `WJsr+.net`and `DC1.clu`. 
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


