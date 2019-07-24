# Cite.net 

## Distributions
### Hits 
```
setwd("C:/Mail.Ru Cloud/ANR HSE/ANR Projects/Mixed methods/WoS2Pajek Data with EXTRA 3rd/Additional search from July 2019")

number<-read.table(file="DC1.clu", sep=",", header=FALSE, skip=2)$V1
t<-table(number)
head(t)
t
years <- as.integer(names(t))
length(years)
years
year <- years[2:37]
year
length(year)

freq <- t[2:37]
length(freq)
freq
yt <- c(0,100,500,1000,2000,3000)
plot(year,freq,cex=1,main="Hits per year", yaxt="n", xlab = "Years", ylab = "Freq", pch=16)
axis(side=2,at=yt, labels=yt)
```

### Cited only works 

```
Y<-read.table(file="DC0.clu", sep=",", header=FALSE, skip=2)$V1
t <- table(Y)
years <- as.integer(names(t))
length(years)
years
year0 <- years[7:243]
freq0 <- t[7:243]

year0

length(freq0)
yt <- c(0,1000,5000,10000,15000, 20000, 30000); 
plot(year0,freq0,cex=1,main="Cited only works per year", yaxt="n", xlab = "Years", ylab = "Freq", pch=16)
axis(side=2,at=yt, labels=yt)

model <- nls(freq0~c*dlnorm(2019-year0,a,b),start=list(c=1e6,a=2,b=0.7))
model
max(freq)
plot(year0,freq0,cex=0.75,main="Cited only works per year", yaxt="n", xlab = "Years", ylab = "Freq")
axis(side=2,at=yt, labels=yt)
lines(year0,predict(model,list(x=2019-year0)),col="red",lw=2)
```
Fitting result: 
```
> model <- nls(freq0~c*dlnorm(2019-year0,a,b),start=list(c=1e6,a=2,b=0.7))
> model
Nonlinear regression model
  model: freq0 ~ c * dlnorm(2019 - year0, a, b)
   data: parent.frame()
        c         a         b 
4.840e+05 2.482e+00 6.227e-01 
 residual sum-of-squares: 24739746

Number of iterations to convergence: 8 
Achieved convergence tolerance: 1.261e-06
```

### Cumulative log 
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

## Most cited works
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



