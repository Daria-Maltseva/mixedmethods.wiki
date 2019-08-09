# Cite.net 

## Distributions

### Cumulative log (from previous dataset) 
```
setwd("C:/Mail.Ru Cloud/ANR HSE/ANR Projects/Mixed methods/Analysis/Stage 3")
d <- read.csv("./Cite_indegree.vec",header=FALSE,skip=1)$V1
t <- table(d)
t
x <- as.numeric(names(t))
plot(x,t,log="xy",pch=16,cex=0.75,main="Cite input degrees / logs")
len <- length(t)
z <- t[len:1]; y <- cumsum(z); z <- y[len:1]
plot(x,z,log="xy",pch=16,cex=0.75,xlab='Degree',ylab='Number', main="Cite input degrees cumulative / logs")
```

### Final dataset

```
setwd("C:/Mail.Ru Cloud/ANR HSE/ANR Projects/Mixed methods/Analysis")

d <- read.csv("./Cite_Indegree.vec",header=FALSE,skip=1)$V1
t <- table(d)
t
x <- as.numeric(names(t))
plot(x,t,log="xy",pch=16,cex=0.75,xlab='Degree',ylab='Number', main="Cite input degrees / logs")
len <- length(t)
z <- t[len:1]; y <- cumsum(z); z <- y[len:1]
plot(x,z,log="xy",pch=16,cex=0.75,xlab='Degree',ylab='Number', main="Cite input degrees cumulative / logs")
```

```
> setwd("C:/Mail.Ru Cloud/ANR HSE/ANR Projects/Mixed methods/Analysis")
> d <- read.csv("./Cite_Indegree.vec",header=FALSE,skip=1)$V1
> t <- table(d)
> t
d
     0      1      2      3      4      5      6      7      8      9     10     11     12     13 
 16505 438040  57994  16710   6814   3397   1969   1174    830    613    468    393    279    252 
    14     15     16     17     18     19     20     21     22     23     24     25     26     27 
   214    167    129    121    111     83     89     71     51     63     48     50     36     28 
    28     29     30     31     32     33     34     35     36     37     38     39     40     41 
    31     40     25     22     25     21     20     14     21     14     17     12     16     12 
    42     43     44     45     46     47     48     49     50     51     52     53     54     55 
    15     14     18     15     12     12      5     17      7      4      8      5      8      9 
    56     57     58     59     60     61     62     63     64     65     66     67     68     69 
     8      5      6      7      8     10      8      4      9      1      9      5      3      2 
    70     71     72     73     74     75     76     77     78     79     80     81     82     83 
     2      5      5      3      3      4      4      2      3      3      1      4      2      6 
    84     85     86     87     88     90     91     92     93     94     95     98     99    100 
     3      1      6      1      2      3      3      2      1      1      3      1      1      1 
   102    103    104    106    107    110    111    112    113    114    116    118    119    120 
     1      1      3      1      2      1      1      2      1      2      2      1      2      1 
   121    122    123    125    126    127    128    129    130    133    136    138    139    140 
     3      1      2      2      1      2      2      1      3      1      1      1      1      1 
   141    142    143    144    146    148    152    154    157    158    161    163    166    167 
     1      1      3      1      1      1      2      1      2      1      3      1      1      1 
   169    170    171    175    176    179    181    186    188    191    202    206    219    222 
     1      1      1      1      1      1      1      1      1      1      1      1      1      1 
   224    231    233    247    250    259    260    261    269    274    277    296    309    326 
     1      1      1      1      1      1      1      1      1      1      1      1      1      1 
   368    392    409    438    444    448    484    557    559    643    657    675    908    991 
     1      1      1      1      2      1      1      1      1      1      1      1      1      1 
  1093   1104 
     1      1 
> x <- as.numeric(names(t))
> plot(x,t,log="xy",pch=16,cex=0.75,main="Cite input degrees / logs")
Warning message:
In xy.coords(x, y, xlabel, ylabel, log) :
  1 x value <= 0 omitted from logarithmic plot
> len <- length(t)
> z <- t[len:1]; y <- cumsum(z); z <- y[len:1]
> plot(x,z,log="xy",pch=16,cex=0.75,xlab='Degree',ylab='Number', main="Cite input degrees cumulative / logs")
Warning message:
In xy.coords(x, y, xlabel, ylabel, log) :
  1 x value <= 0 omitted from logarithmic plot
> plot(x,t,log="xy",pch=16,cex=0.75,xlab='Degree',ylab='Number', main="Cite input degrees / logs")
Warning message:
In xy.coords(x, y, xlabel, ylabel, log) :
  1 x value <= 0 omitted from logarithmic plot
> len <- length(t)
> z <- t[len:1]; y <- cumsum(z); z <- y[len:1]
> plot(x,z,log="xy",pch=16,cex=0.75,xlab='Degree',ylab='Number', main="Cite input degrees cumulative / logs")
Warning message:
In xy.coords(x, y, xlabel, ylabel, log) :
  1 x value <= 0 omitted from logarithmic plot
> 
```

## Network simplificatin 
```
==============================================================================
1. C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Mixed methods\Data\2019_FINAL DATASET\Cite.net (547407)
==============================================================================
Number of vertices (n): 547407
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                772665              0
----------------------------------------------------------
Number of loops                          30              0
Number of multiple lines               3130              0
----------------------------------------------------------

Density [loops allowed] = 0.00000258
Average Degree = 2.82300007
```
Remove loops     
Remove - multiple lines - single line 
`Simplification (Single line)` 
```
==============================================================================
4. Simplification (Single Line) of N3 (547407)
==============================================================================
Number of vertices (n): 547407
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                769508              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.00000257
Density2 [no loops allowed] = 0.00000257
Average Degree = 2.81146569
```

## Most cited works (old)
```
1	978	CRESWELL_J(2007):	Creswell J. W.	Designing and conducting mixed methods research	*****	2007
2	957	CRESWELL_J(2011):	Creswell J. W.	Best Practices for Mixed Methods Research in the Health Sciences	*****	2011
3	935	BRAUN_V(2006)3:77	Braun V.	Using thematic analysis in psychology	QUAL RES PSYCHOL	2006
4	813	MILES_M(1994):	Miles M.	Qualitative data analysis: An expanded sourcebook	*****	1994
5	593	PATTON_M(2002):	Patton M. G.	Qualitative research and evaluation methods	*****	2002
6	585	GLASER_B(1967):	Glaser, B.G.	The Discovery of Grounded Theory: Strategies for Qualitative Research	*****	1967
7	554	JOHNSON_R(2004)33:14	Johnson, R. B.	Mixed methods research: A research paradigm whose time has come	*****	2004
8	502	LINCOLN_Y(1985):	Lincoln Y.S.	Naturalistic inquiry	*****	1985
9	469	CRESWELL_J(2003):	Creswell J. W.	Research design: Qualitative, quantitative, and mixed methods approaches. 4th edition	*****	2003
10	444	CARACELL_V(1989)11:255	Caracelli, Valerie J	Toward a conceptual framework for mixed-method evaluation designs	*****	1989
11	422	HSIEH_H(2005)15:1277	Hsieh HF	Three approaches to qualitative content analysis	QUAL HEALTH RES	2005
12	407	STRAUSS_A(1998):	Strauss A. L.	Basics of qualitative research	*****	1998
13	406	JOHNSON_R(2007)1:112	Johnson, RB	Toward a Definition of Mixed Methods Research	J MIX METHOD RES	2007
14	378	TASHAKKO_A(2003):	Tashakkori, A	Handbook of mixed methods in social and behavioral research	*****	2003
15	341	TEDDLIE_C(2009):	Teddlie, Charles	 Foundations of mixed methods research: Integrating quantitative and qualitative approaches in the social and behavioral sciences	*****	2009
16	327	CRESWELL_J(2009):	Creswell J. W.	 Research design: Qualitative, quantitative, and mixed methods approaches	*****	2009
17	322	TASHAKKO_A(1998):	Tashakkori, Abbas	 Mixed methodology: Combining qualitative and quantitative approaches	*****	1998
18	298	STRAUSS_A(1990):	Strauss A. L.	Basics of qualitative research	*****	1990
19	285	COHEN_J(1988):	Cohen J. 	Statistical Power Analysis for the Behavioral Sciences 	*****	1988
21	249	CRESWELL_J(2003):209	Creswell, John W	 Advanced mixed methods research designs	*****	2003
22	242	CHARMAZ_K(2006):	Charmaz K. 	Constructing grounded theory: A practical guide through qualitative analysis	*****	2006
23	236	PATTON_M(1990):	Patton MQ	Qualitative evaluation and research methods	*****	1990
25	227	GREENE_J(2007):	Greene, Jennifer C	 Mixed methods in social inquiry	*****	2007
28	212	BRYMAN_A(2006)6:97	Bryman, Alan	 Integrating quantitative and qualitative research: how is it done?	*****	2006
30	198	CRESWELL_J(2013):	Morgan, DL	 Paradigms Lost and Pragmatism Regained Methodological Implications of Combining Qualitative and Quantitative Methods	J MIX METHOD RES	2007
```

## Most cited works - FINAL dataset
```
```

## Boundary Cite 
Simplify network 
```
  Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     13555    2.7151     13555    2.7151 HILL_M(2018)34:71
         1    403318   80.7846    416873   83.4997 ABBOTT_L(2015)26:340
         2     51722   10.3599    468595   93.8596 BRASHERS_D(2004)16:305
         3     14692    2.9428    483287   96.8024 CHESNEY_M(1999)42:1162
         4      6023    1.2064    489310   98.0088 KALICHMA_S(2003)26:315
         5      2998    0.6005    492308   98.6093 CRESWELL_J(2015):57
         6      1710    0.3425    494018   98.9518 BOHREN_M(2014)11:71
         7      1082    0.2167    495100   99.1686 HEALTH_R(2013):
```
Treshold 2
```
==============================================================================
13. Binarized C9 [3-*] (499251)
==============================================================================
Dimension: 499251
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    468595   93.8596    468595   93.8596 ABBOTT_L(2015)26:340
         1     30656    6.1404    499251  100.0000 CHESNEY_M(1999)42:1162
 ----------------------------------------------------------------
       Sum    499251  100.0000
```
`DC.clu`
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    482624   96.6696    482624   96.6696 ABBOTT_L(2015)26:340
         1     16627    3.3304    499251  100.0000 HILL_M(2018)34:71
 ----------------------------------------------------------------
       Sum    499251  100.0000
```
Binarized + DC partitions   
Max (First, Second)
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    452752   90.6862    452752   90.6862 ABBOTT_L(2015)26:340
         1     46499    9.3138    499251  100.0000 CHESNEY_M(1999)42:1162
 ----------------------------------------------------------------
       Sum    499251  100.0000
```
## Key Routes 
1-30    
Multiply by 100 for pic    



