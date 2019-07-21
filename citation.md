# Cite.net 

## Distribution of hits 
```
setwd("C:/Mail.Ru Cloud/ANR HSE/ANR Projects/Mixed methods/WoS2Pajek Data with EXTRA 3rd/Additional search from July 2019")

### Hits 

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

