# Keywords analysis 

## Reduced network WK 
`WK`
```
==============================================================================
Info on 2-Mode Network 1. C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Mixed methods\Data\2019_FINAL DATASET_copy\WK.net [2-Mode] (563888)
==============================================================================
Number of vertices (n): 563888
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                405998              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines              30826              0
----------------------------------------------------------

2-Mode Network: Rows=547407, Cols=16481
Density [2-Mode] = 0.00004500
Average Degree = 1.43999518
```
Simplification (multiple line - single line)
```
==============================================================================
Info on 2-Mode Network 2. Simplification (Single Line) of N1 (563888)
==============================================================================
Number of vertices (n): 563888
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                375172              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=547407, Cols=16481
Density [2-Mode] = 0.00004158
Average Degree = 1.33066141
```
DC partition - as 1st         
Constant partition [1] of size 16481 - as 2nd          
Fuse partitions    
Operations -- Network + Partition -- Extract subnetwrk 1-*    

```
==============================================================================
Extracting Subnetwork according to Partition
==============================================================================
 Time spent:  0:00:00

==============================================================================
Info on 2-Mode Network 3. Extracting N2 according to C3 [1-*] (34650)
==============================================================================
Number of vertices (n): 34650
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                375172              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=18169, Cols=16481
Density [2-Mode] = 0.00125290
Average Degree = 21.65494949
```
2-mode network - Partition into 2 modes    
Binarize partition   
```
==============================================================================
6. Binarized C5 [1] (34650)
==============================================================================
Dimension: 34650
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     16481   47.5642     16481   47.5642 disclosure
         1     18169   52.4358     34650  100.0000 HILL_M(2018)34:71
 ----------------------------------------------------------------
       Sum     34650  100.0000
```
Input degree partition    
Max of 2 partitions   
Extract subnetwork     
---> we did not need to do this, as the N of Keywords is the same (they exist only for hits) 
Saved as `WKr`

### Indegree -- most used keywords 
Based on Simplified network    
```
==============================================================================
1. Input Degree of N2 (563888)
==============================================================================
Dimension: 563888
The lowest value:                         0.0000
The highest value:                     8367.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1    547444                   8367.0000   method
         2    547441                   8251.0000   mix
         3    547420                   5355.0000   health
         4    547528                   4592.0000   study
         5    547428                   4447.0000   care
         6    547418                   3743.0000   research
         7    547531                   2756.0000   education
         8    547539                   2190.0000   student
         9    547454                   2079.0000   intervention
        10    547735                   2054.0000   use
        11    547574                   2012.0000   patient
        12    547424                   1957.0000   social
        13    547662                   1950.0000   management
        14    547439                   1881.0000   qualitative
        15    547413                   1873.0000   service
        16    547544                   1835.0000   experience
        17    547499                   1814.0000   quality
        18    547540                   1783.0000   child
        19    547522                   1740.0000   community
        20    547520                   1639.0000   practice
        21    547742                   1602.0000   trial
        22    547737                   1572.0000   program
        23    547605                   1569.0000   life
        24    547578                   1561.0000   base
        25    547525                   1550.0000   analysis
        26    547734                   1546.0000   impact
        27    547527                   1487.0000   model
        28    547595                   1484.0000   perception
        29    547690                   1450.0000   development
        30    547489                   1431.0000   evaluation
        31    547602                   1377.0000   behavior
        32    547517                   1331.0000   self
        33    547849                   1315.0000   school
        34    547722                   1288.0000   approach
        35    547487                   1280.0000   risk
        36    547551                   1273.0000   perspective
        37    547771                   1269.0000   outcome
        38    547422                   1261.0000   woman
        39    547608                   1222.0000   people
        40    547416                   1209.0000   support
        41    547826                   1185.0000   control
        42    547526                   1168.0000   learn
        43    547472                   1166.0000   knowledge
        44    547841                   1152.0000   design
        45    547558                   1143.0000   adult
        46    547947                   1104.0000   family
        47    547470                   1104.0000   mental
        48    547566                   1025.0000   attitude
        49    548032                    993.0000   clinical
        50    548036                    980.0000   teacher
--------------------------------------------------------
Sum (all values):                    375172.0000
```

### Indegree distribution in R
```
setwd("C:/Mail.Ru Cloud/ANR HSE/ANR Projects/Mixed methods/Analysis/Keywords")

number<-read.table(file="WKr_Indegree.vec", sep=",", header=FALSE, skip=1)
t<-table(number)
head(t)
t
length (t)
names(t)
articles <- as.integer(names(t))
typeof(articles)
length(articles)
x <- articles[2:450]
y <- as.vector(t[2:450])
              ### xt <- c(1,5,10,50,100,500, 1000, 2000, 2500)
               plot (x,y,log="xy",pch=16, xlab="N of works", ylab="N of keywords", main="N of works per keyword")
               axis(side=1,at=xt, labels=xt)
```
Saved plot in the folder 

### Partition by Indegree
```
==============================================================================
14. Extracting from C9 vertices determined by C13 [1-*] (16481)
==============================================================================
Dimension: 16481
The lowest value:     1
The highest value: 8367

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1      7695   46.6901      7695   46.6901       196
         2      2069   12.5538      9764   59.2440       226
         3      1112    6.7472     10876   65.9911        67
         4       703    4.2655     11579   70.2567       146
         5       495    3.0035     12074   73.2601       128
         6       366    2.2207     12440   75.4809       200
         7       312    1.8931     12752   77.3739       170
         8       260    1.5776     13012   78.9515       224
         9       220    1.3349     13232   80.2864       209
        10       206    1.2499     13438   81.5363       390
        11       153    0.9283     13591   82.4647        30
        12       132    0.8009     13723   83.2656       179
        13       118    0.7160     13841   83.9816        33
        14       108    0.6553     13949   84.6369        45
        15        92    0.5582     14041   85.1951        31
        16        86    0.5218     14127   85.7169        35
        17        76    0.4611     14203   86.1780       237
        18        85    0.5157     14288   86.6938       301
        19        65    0.3944     14353   87.0882       584
        20        61    0.3701     14414   87.4583        81
        21        57    0.3459     14471   87.8041       238
        22        58    0.3519     14529   88.1561       692
        23        43    0.2609     14572   88.4170       723
        24        38    0.2306     14610   88.6475       325
        25        38    0.2306     14648   88.8781       940
        26        41    0.2488     14689   89.1269       230
        27        41    0.2488     14730   89.3756       181
        28        37    0.2245     14767   89.6001        58
        29        39    0.2366     14806   89.8368       176
        30        43    0.2609     14849   90.0977       223
```
This means that 46.7% of words are presented only once, 12.5% -- twice, etc... In general, 90% of keywords are presented only in 30 journals (= 30 times). 

## Networks of keywords co-occurence 
### Regular 
WKr    
Transpose, choose as 1st netw   
WKr - choose as 2nd    
Multiply    
`KK`
```
==============================================================================
5. KK (16481)
==============================================================================
Number of vertices (n): 16481
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1        1920983              0
Number of lines with value#1         897430              0
----------------------------------------------------------
Total number of lines               2818413              0
----------------------------------------------------------
Number of loops                       16481              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density [loops allowed] = 0.01037618
Average Degree = 342.01965900
```
Get loops --- Remove loops ---> `KKc`     
Arcs to Edges, Bidirected only, MIN  ---> `KK_clean`     
```
==============================================================================
7. Bidirected Arcs to Edges (MIN) of N6 (16481)
==============================================================================
Number of vertices (n): 16481
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0         956644
Number of lines with value#1              0         444322
----------------------------------------------------------
Total number of lines                     0        1400966
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.01031550
Density2 [no loops allowed] = 0.01031613
Average Degree = 170.00982950
```
Islands [2, 50]: pairs of nodes + 50; [2, 100]: pairs of nodes + 100  
[5,100]: 1 island of 100 nodes    
Link cut:      
Remove lines with values lower then (600) = 38 nodes  
(411) = 76 nodes   
(400) = 78 nodes 
(350) = 92 nodes 

Remove `mix` and `method`(34, 37)
Islands [5,100] = 99 nodes          
Link cut: 
(350) = 77 nodes 
(300) = 95 nodes 

### Normalized

`WKr`
2-Mode Network: Rows=18169, Cols=16481
Play macro norm2.mcr (18169)

Normalized network -- Transpose 2-mode -- Choose it as 1st  
Normalized - as 2nd     
Multiply
`KKnorm` network 
```
==============================================================================
19. KK_norm (16481)
==============================================================================
Number of vertices (n): 16481
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0              0
Number of lines with value#1        2818413              0
----------------------------------------------------------
Total number of lines               2818413              0
----------------------------------------------------------
Number of loops                       16481              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density [loops allowed] = 0.01037618
Average Degree = 342.01965900
```
Arcs to Edges --> Bidirected only - MIN    
Loops - Get loops - Remove loops    
`21. KK_norm_clean no loops (16481)`

Line cut: 1.7 = 30, 1 = 66, 0.85 = 82 nodes 
Islands: [2, 200] = 1 island of 200 nodes, several -- of 3 nodes, a lot -- of 2 nodes; [5,200] = 1 island of 200 nodes. 
[5,100] = 1 island of 100 (saved as `KK_norm_(100 nodes)`) 
-----
Then tried: 
`mix` and `method` = 34 and 37 -- delete the line (still 1 island of 200)    
`mix` and `method` = 34 and 37 -- remove the nodes  (still 1 island of 200)    
[5,100]: 1 island of 100 nodes 

### Newman normalized 
`WKr`
play macro2p.mcr (Newmans normalization) [18169] - number of works 

1) Normalized network N (previous) -- Transposed 
2) Newman normalized network N'
Multiply     
`KK_norm_newman`
```
==============================================================================
40. KK_norm_newman (16481)
==============================================================================
Number of vertices (n): 16481
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0              0
Number of lines with value#1        2818413              0
----------------------------------------------------------
Total number of lines               2818413              0
----------------------------------------------------------
Number of loops                       16481              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density [loops allowed] = 0.01037618
Average Degree = 342.01965900
```
Remove loops 
Arcs to Edges - Bidirected - SUM
`KK_norm_newman_clean`
```
==============================================================================
42. KK_norm_newman_clean (16481)
==============================================================================
Number of vertices (n): 16481
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0              0
Number of lines with value#1              0        1400966
----------------------------------------------------------
Total number of lines                     0        1400966
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.01031550
Density2 [no loops allowed] = 0.01031613
Average Degree = 170.00982950
```
line cut: 
Islands: [2,200]: 81 island, 1 of 3, 1 of 200, others of 2; [5,75]: 1 of 75 
[5,100] = 1 island of 100 nodes  (saved as `KK_norm_newman(100 nodes)`) 

----
Try to remove `mix` and `method` 
```
==============================================================================
45. Removing vertices [34,37] from N42 (16479)
==============================================================================
Number of vertices (n): 16479
```
Islands: [2,200]: 2, 3, and 200; [5,100]: 1 island of 100 (saved as `KK_norm_newman_w34-37(100 nodes)`) 

!!! I guess, for now this is the best results are without 'mix` and 'method` in both normalized networks

