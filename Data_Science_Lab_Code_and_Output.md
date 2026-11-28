**Data Science Lab – R Programs**


**Program 1**

**Code:**

```r
x <- c(1, 2, 3, 4, 5)
y <- c(2, 4, 6, 8, 10)

cor_test_result <- cor.test(x, y, method = "pearson")
print(cor_test_result)

data <- data.frame(
  var1 = c(1, 2, 3, 4, 5),
  var2 = c(2, 4, 6, 8, 10),
  var3 = c(5, 6, 7, 8, 9)
)
cor_matrix <- cor(data, method = "pearson")
print(cor_matrix)

group1 <- c(1, 2, 3, 4, 5)
group2 <- c(2, 3, 4, 5, 6)

t_test_result <- t.test(group1, group2, var.equal = TRUE)
print(t_test_result)

group <- factor(c("A", "A", "B", "B", "C", "C"))
value <- c(1, 2, 3, 4, 5, 6)

anova_result <- aov(value ~ group)
summary(anova_result)
```

**Output:** (no text output in the manual – it is an image there)


**Program 2**

**Code:**

```r
library(dplyr)
library(ggplot2)
library(corrplot)
cars_multi <-read.csv("cars_multi.csv")
cars_price <-read.csv("cars_price.csv")

head(cars_multi)
head(cars_price)
dim(cars_multi)
dim(cars_price)
cars <-left_join(cars_multi, cars_price, by ="ID")

colnames(cars)
sum(!complete.cases(cars))
summary(cars)
str(cars)

ggplot(cars, aes(mpg)) +
geom_histogram(binwidth =5) +
labs(title ="Histogram of MPG", y ="Count") +
theme_classic()

ggplot(cars, aes(cylinders)) +
geom_bar() +
labs(title ="Cylinders", y ="Count") +
theme_classic()

boxplot(cars$displacement, data=cars$displacement, main="Box Plot Displacement",
xlab="", ylab="Displacement")

count(cars[as.character(cars$horsepower) == "?",])

ggplot(cars, aes(weight)) +
geom_histogram(binwidth =5) +
labs(title ="Histogram of Weight", y ="Count") +
theme_classic()

ggplot(cars, aes(acceleration)) +
geom_density() +
labs(title ="Density of Weight") +
theme_classic()

to_Plot <-as.data.frame(table(cars$model))
colnames(to_Plot) <-c("Model", "Frequency")

ggplot(to_Plot, aes(x = Model, y = Frequency)) +
geom_bar(stat ="identity") +
labs(title ="Model") +
theme_classic()

ggplot(cars, aes(origin)) +
geom_bar() +
labs(title ="Origin", y ="Count") +
theme_classic()

cars$price <-as.integer(cars$price)

boxplot(cars$price, data=cars$price, main="Price BoxPLot",
xlab="", ylab="Price")

to_Plot <-as.data.frame(table(cars$price))
colnames(to_Plot) <-c("Price", "Frequency")

ggplot(head(to_Plot[ order(-to_Plot[,2]), ]), aes(x =reorder(Price, Frequency), y = Frequency)) +
geom_bar(stat ="identity") +
labs(title ="Common Price", x ="Price") +
theme_classic() +
coord_flip()

cars$horsepower <-as.numeric(as.character(cars$horsepower))
cars <-cars[complete.cases(cars),]

cars <-cars[,-1]

nums <-sapply(cars, is.numeric)
correlations <-cor(cars[,nums])
corrplot(correlations, order ="hclust")
```

**Output:**

```
  ID mpg cylinders displacement horsepower weight acceleration model origin
1  1  18         8          307        130   3504         12.0    70      1
2  2  15         8          350        165   3693         11.5    70      1
3  3  18         8          318        150   3436         11.0    70      1
4  4  16         8          304        150   3433         12.0    70      1
5  5  17         8          302        140   3449         10.5    70      1
6  6  15         8          429        198   4341         10.0    70      1
                   car_name
1 chevrolet chevelle malibu
2         buick skylark 320
3        plymouth satellite
4             amc rebel sst
5               ford torino
6          ford galaxie 500
  ID    price
1  1 25561.59
2  2 24221.42
3  3 27240.84
4  4 33684.97
5  5 20000.00
6  6 30000.00
[1] 398  10
[1] 398   2
 [1] "ID"           "mpg"          "cylinders"    "displacement" "horsepower"
 [6] "weight"       "acceleration" "model"        "origin"       "car_name"
[11] "price"
[1] 0
       ID             mpg          cylinders      displacement
 Min.   :  1.0   Min.   : 9.00   Min.   :3.000   Min.   : 68.0
 1st Qu.:100.2   1st Qu.:17.50   1st Qu.:4.000   1st Qu.:104.2
 Median :199.5   Median :23.00   Median :4.000   Median :148.5
 Mean   :199.5   Mean   :23.51   Mean   :5.455   Mean   :193.4
 3rd Qu.:298.8   3rd Qu.:29.00   3rd Qu.:8.000   3rd Qu.:262.0
 Max.   :398.0   Max.   :46.60   Max.   :8.000   Max.   :455.0
  horsepower            weight      acceleration       model
 Length:398         Min.   :1613   Min.   : 8.00   Min.   :70.00
 Class :character   1st Qu.:2224   1st Qu.:13.82   1st Qu.:73.00
 Mode  :character   Median :2804   Median :15.50   Median :76.00
                    Mean   :2970   Mean   :15.57   Mean   :76.01
                    3rd Qu.:3608   3rd Qu.:17.18   3rd Qu.:79.00
                    Max.   :5140   Max.   :24.80   Max.   :82.00
     origin        car_name             price
 Min.   :1.000   Length:398         Min.   : 1598
 1st Qu.:1.000   Class :character   1st Qu.:23110
 Median :1.000   Mode  :character   Median :30000
 Mean   :1.573                      Mean   :29684
 3rd Qu.:2.000                      3rd Qu.:36430
 Max.   :3.000                      Max.   :53746
'data.frame':    398 obs. of  11 variables:
 $ ID          : int  1 2 3 4 5 6 7 8 9 10 ...
 $ mpg         : num  18 15 18 16 17 15 14 14 14 15 ...
 $ cylinders   : int  8 8 8 8 8 8 8 8 8 8 ...
 $ displacement: num  307 350 318 304 302 429 454 440 455 390 ...
 $ horsepower  : chr  "130" "165" "150" "150" ...
 $ weight      : int  3504 3693 3436 3433 3449 4341 4354 4312 4425 3850 ...
 $ acceleration: num  12 11.5 11 12 10.5 10 9 8.5 10 8.5 ...
 $ model       : int  70 70 70 70 70 70 70 70 70 70 ...
 $ origin      : int  1 1 1 1 1 1 1 1 1 1 ...
 $ car_name    : chr  "chevrolet chevelle malibu" "buick skylark 320" "plymouth satellite" "amc rebel sst" ...
 $ price       : num  25562 24221 27241 33685 20000 ...
  n
1 6
Warning: NAs introduced by coercion
Warning: NAs introduced by coercion
```


**Program 3**

**Code:**

```r
library(dplyr)
library(ggplot2)
library(caret)
library(datarium)

data("marketing", package ="datarium")

head(marketing)
dim(marketing)
summary(marketing)
str(marketing)
sum(!complete.cases(marketing))
ggplot(marketing, aes(sales)) +
geom_histogram(binwidth =5) +
labs(title ="Histogram of Sales", y ="Count") +
theme_classic()

ggplot(marketing, aes(x = youtube, y = sales)) +
geom_point() +
stat_smooth()

cor(marketing$sales, marketing$youtube)
set.seed(123)
training.samples <-marketing$sales %>%createDataPartition(p =0.8, list =FALSE)

train.data <-marketing[training.samples,]
test.data <-marketing[-training.samples,]

model <-lm(sales ~youtube, data = train.data)

summary(model)$coef

predictions <-model %>%predict(test.data)

RMSE(predictions, test.data$sales)
R2(predictions, test.data$sales)
newdata <-data.frame(youtube=c(0,1000))

predictions <-model %>%predict(newdata)
predictions
```

**Output:**

```
  youtube facebook newspaper sales
1  276.12    45.36     83.04 26.52
2   53.40    47.16     54.12 12.48
3   20.64    55.08     83.16 11.16
4  181.80    49.56     70.20 22.20
5  216.96    12.96     70.08 15.48
6   10.44    58.68     90.00  8.64
[1] 200   4
    youtube          facebook       newspaper          sales
 Min.   :  0.84   Min.   : 0.00   Min.   :  0.36   Min.   : 1.92
 1st Qu.: 89.25   1st Qu.:11.97   1st Qu.: 15.30   1st Qu.:12.45
 Median :179.70   Median :27.48   Median : 30.90   Median :15.48
 Mean   :176.45   Mean   :27.92   Mean   : 36.66   Mean   :16.83
 3rd Qu.:262.59   3rd Qu.:43.83   3rd Qu.: 54.12   3rd Qu.:20.88
 Max.   :355.68   Max.   :59.52   Max.   :136.80   Max.   :32.40
'data.frame':    200 obs. of  4 variables:
 $ youtube  : num  276.1 53.4 20.6 181.8 217 ...
 $ facebook : num  45.4 47.2 55.1 49.6 13 ...
 $ newspaper: num  83 54.1 83.2 70.2 70.1 ...
 $ sales    : num  26.5 12.5 11.2 22.2 15.5 ...
[1] 0
Looking at Sales attribute
`geom_smooth()` using method = 'loess' and formula 'y ~ x'
[1] 0.7822244
              Estimate  Std. Error  t value     Pr(>|t|)
(Intercept) 8.58914961 0.616044182 13.94242 1.987874e-29
youtube     0.04671639 0.003003398 15.55451 8.019035e-34
[1] 3.687985
[1] 0.6582824
[1] 8.58915
[2] 55.30554
```


**Program 4**

**Code:**

```r
library(tidyverse)
library(ggplot2)
library(caret)
library(datarium)

data("marketing", package ="datarium")

head(marketing)
dim(marketing)
summary(marketing)
str(marketing)
sum(!complete.cases(marketing))
ggplot(marketing, aes(sales)) +
geom_histogram(binwidth =5) +
labs(title ="Histogram of Sales", y ="Count") +
theme_classic()

ggplot(marketing, aes(x = youtube, y = sales)) +
geom_point() +
stat_smooth()

cor(marketing$sales, marketing$youtube)
cor(marketing$sales, marketing$facebook)
cor(marketing$sales, marketing$newspaper)
set.seed(123)
training.samples <-marketing$sales %>%createDataPartition(p =0.8, list =FALSE)

train.data <-marketing[training.samples,]
test.data <-marketing[-training.samples,]

model <-lm(sales ~youtube +facebook +newspaper, data = train.data)
model <-lm(sales ~., data = train.data)
summary(model)$coef

predictions <-model %>%predict(test.data)

RMSE(predictions, test.data$sales)
R2(predictions, test.data$sales)
newdata <-data.frame(youtube=2000, facebook=1000, newspaper=1000)
predictions <-model %>%predict(newdata)
predictions
```

**Output:**

```
  youtube facebook newspaper sales
1  276.12    45.36     83.04 26.52
2   53.40    47.16     54.12 12.48
3   20.64    55.08     83.16 11.16
4  181.80    49.56     70.20 22.20
5  216.96    12.96     70.08 15.48
6   10.44    58.68     90.00  8.64
[1] 200   4
    youtube          facebook       newspaper          sales
 Min.   :  0.84   Min.   : 0.00   Min.   :  0.36   Min.   : 1.92
 1st Qu.: 89.25   1st Qu.:11.97   1st Qu.: 15.30   1st Qu.:12.45
 Median :179.70   Median :27.48   Median : 30.90   Median :15.48
 Mean   :176.45   Mean   :27.92   Mean   : 36.66   Mean   :16.83
 3rd Qu.:262.59   3rd Qu.:43.83   3rd Qu.: 54.12   3rd Qu.:20.88
 Max.   :355.68   Max.   :59.52   Max.   :136.80   Max.   :32.40
'data.frame':    200 obs. of  4 variables:
 $ youtube  : num  276.1 53.4 20.6 181.8 217 ...
 $ facebook : num  45.4 47.2 55.1 49.6 13 ...
 $ newspaper: num  83 54.1 83.2 70.2 70.1 ...
 $ sales    : num  26.5 12.5 11.2 22.2 15.5 ...
[1] 0
Looking at Sales attribute
`geom_smooth()` using method = 'loess' and formula 'y ~ x'
[1] 0.7822244
[1] 0.5762226
[1] 0.228299
               Estimate  Std. Error    t value     Pr(>|t|)
(Intercept) 3.594141778 0.420814685  8.5409134 1.054115e-14
youtube     0.044635905 0.001552128 28.7578721 1.125356e-64
facebook    0.188823227 0.009528828 19.8159966 1.090250e-44
newspaper   0.002839757 0.006441963  0.4408217 6.599447e-01
[1] 1.965508
[1] 0.9049049
[1] 284.5289
```


**Program 5**

**Code:**

```r
loan <-read.csv("credit_data.csv")

str(loan)

loan.subset <-loan[c('Creditability','Age..years.','Sex...Marital.Status','Occupation','Account.Balance','Credit.Amount','Length.of.current.employment','Purpose')]

str(loan.subset)

head(loan.subset)

normalize <-function(x) {
return ((x -min(x)) /(max(x) -min(x))) }

loan.subset.n <-as.data.frame(lapply(loan.subset[,2:8], normalize))
head(loan.subset.n)
set.seed(123)
dat.d <-sample(1:nrow(loan.subset.n),size=nrow(loan.subset.n)*0.7,replace=FALSE)

train.loan <-loan.subset[dat.d,]
test.loan <-loan.subset[-dat.d,]

train.loan_labels <-loan.subset[dat.d,1]
test.loan_labels <-loan.subset[-dat.d,1]

library(class)

NROW(train.loan_labels)

knn.26<-knn(train=train.loan, test=test.loan, cl=train.loan_labels, k=26)
knn.27<-knn(train=train.loan, test=test.loan, cl=train.loan_labels, k=27)

ACC.26<-100*sum(test.loan_labels ==knn.26)/NROW(test.loan_labels)
ACC.27<-100*sum(test.loan_labels ==knn.27)/NROW(test.loan_labels)

ACC.26
ACC.27

table(knn.26 ,test.loan_labels)
knn.26
table(knn.27 ,test.loan_labels)
knn.27

library(caret)
confusionMatrix(table(knn.26 ,test.loan_labels))

i=1
k.optm=1
for (i in 1:28){
  knn.mod <-knn(train=train.loan, test=test.loan, cl=train.loan_labels, k=i)
  k.optm[i] <-100*sum(test.loan_labels ==knn.mod)/NROW(test.loan_labels)
  k=i
cat(k,'=',k.optm[i],'') }
plot(k.optm, type="b", xlab="K- Value",ylab="Accuracy level")
```

**Output:**

```
'data.frame':    1000 obs. of  21 variables:
 $ Creditability                    : int  1 1 1 1 1 1 1 1 1 1 ...
 $ Account.Balance                  : int  1 1 2 1 1 1 1 1 4 2 ...
 $ Duration.of.Credit..month.       : int  18 9 12 12 12 10 8 6 18 24 ...
 $ Payment.Status.of.Previous.Credit: int  4 4 2 4 4 4 4 4 4 2 ...
 $ Purpose                          : int  2 0 9 0 0 0 0 0 3 3 ...
 $ Credit.Amount                    : int  1049 2799 841 2122 2171 2241 3398 1361 1098 3758 ...
 $ Value.Savings.Stocks             : int  1 1 2 1 1 1 1 1 1 3 ...
 $ Length.of.current.employment     : int  2 3 4 3 3 2 4 2 1 1 ...
 $ Instalment.per.cent              : int  4 2 2 3 4 1 1 2 4 1 ...
 $ Sex...Marital.Status             : int  2 3 2 3 3 3 3 3 2 2 ...
 $ Guarantors                       : int  1 1 1 1 1 1 1 1 1 1 ...
 $ Duration.in.Current.address      : int  4 2 4 2 4 3 4 4 4 4 ...
 $ Most.valuable.available.asset    : int  2 1 1 1 2 1 1 1 3 4 ...
 $ Age..years.                      : int  21 36 23 39 38 48 39 40 65 23 ...
 $ Concurrent.Credits               : int  3 3 3 3 1 3 3 3 3 3 ...
 $ Type.of.apartment                : int  1 1 1 1 2 1 2 2 2 1 ...
 $ No.of.Credits.at.this.Bank       : int  1 2 1 2 2 2 2 1 2 1 ...
 $ Occupation                       : int  3 3 2 2 2 2 2 2 1 1 ...
 $ No.of.dependents                 : int  1 2 1 2 1 2 1 2 1 1 ...
 $ Telephone                        : int  1 1 1 1 1 1 1 1 1 1 ...
 $ Foreign.Worker                   : int  1 1 1 2 2 2 2 2 1 1 ...
'data.frame':    1000 obs. of  8 variables:
 $ Creditability               : int  1 1 1 1 1 1 1 1 1 1 ...
 $ Age..years.                 : int  21 36 23 39 38 48 39 40 65 23 ...
 $ Sex...Marital.Status        : int  2 3 2 3 3 3 3 3 2 2 ...
 $ Occupation                  : int  3 3 2 2 2 2 2 2 1 1 ...
 $ Account.Balance             : int  1 1 2 1 1 1 1 1 4 2 ...
 $ Credit.Amount               : int  1049 2799 841 2122 2171 2241 3398 1361 1098 3758 ...
 $ Length.of.current.employment: int  2 3 4 3 3 2 4 2 1 1 ...
 $ Purpose                     : int  2 0 9 0 0 0 0 0 3 3 ...
  Creditability Age..years. Sex...Marital.Status Occupation Account.Balance
1             1          21                    2          3               1
2             1          36                    3          3               1
3             1          23                    2          2               2
4             1          39                    3          2               1
5             1          38                    3          2               1
6             1          48                    3          2               1
  Credit.Amount Length.of.current.employment Purpose
1          1049                            2       2
2          2799                            3       0
3           841                            4       9
4          2122                            3       0
5          2171                            3       0
6          2241                            2       0
  Age..years. Sex...Marital.Status Occupation Account.Balance Credit.Amount
1  0.03571429            0.3333333  0.6666667       0.0000000    0.04396390
2  0.30357143            0.6666667  0.6666667       0.0000000    0.14025531
3  0.07142857            0.3333333  0.3333333       0.3333333    0.03251898
4  0.35714286            0.6666667  0.3333333       0.0000000    0.10300429
5  0.33928571            0.6666667  0.3333333       0.0000000    0.10570045
6  0.51785714            0.6666667  0.3333333       0.0000000    0.10955211
  Length.of.current.employment Purpose
1                         0.25     0.2
2                         0.50     0.0
3                         0.75     0.9
4                         0.50     0.0
5                         0.50     0.0
6                         0.25     0.0
[1] 700
[1] 68.66667
[1] 69
      test.loan_labels
knn.26   0   1
     0   8   7
     1  87 198
  [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 0 1 1 1
 [38] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 0 1 1 1
 [75] 0 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 0 1 1 1 1 1 1 1 1 1 1 1
[112] 0 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1
[149] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 0 1 1 1 0 0 1 1 1 1 1 1 1 1 1 1
[186] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1
[223] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 0 1 0 1 1 1 1 1 1
[260] 1 1 1 1 0 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 0 1 1 1 1 1 1 0 0 1 1 1 1
[297] 1 1 1 0
Levels: 0 1
      test.loan_labels
knn.27   0   1
     0   8   6
     1  87 199
  [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 0 1 1 1
 [38] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 0 1 1 1
 [75] 0 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1
[112] 0 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1
[149] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 0 1 1 1 0 0 1 1 1 1 1 1 1 1 1 1
[186] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1
[223] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 0 1 0 1 1 1 1 1 1
[260] 1 1 1 1 0 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 0 1 1 1 1 1 1 0 0 1 1 1 1
[297] 1 1 1 0
Levels: 0 1
Loading required package: ggplot2
Loading required package: lattice
Confusion Matrix and Statistics

      test.loan_labels
knn.26   0   1
     0   8   7
     1  87 198

               Accuracy : 0.6867
                 95% CI : (0.6309, 0.7387)
    No Information Rate : 0.6833
    P-Value [Acc > NIR] : 0.4783

                  Kappa : 0.0647

 Mcnemar's Test P-Value : 3.693e-16

            Sensitivity : 0.08421
            Specificity : 0.96585
         Pos Pred Value : 0.53333
         Neg Pred Value : 0.69474
             Prevalence : 0.31667
         Detection Rate : 0.02667
   Detection Prevalence : 0.05000
      Balanced Accuracy : 0.52503

       'Positive' Class : 0

1 = 57.33333 2 = 59.33333 3 = 59.33333 4 = 57.66667 5 = 62.66667 6 = 62 7 = 64.66667 8 = 66 9 = 67 10 = 65 11 = 66.66667 12 = 66 13 = 68 14 = 67.66667 15 = 67.33333 16 = 67.66667 17 = 69 18 = 69 19 = 69 20 = 68.33333 21 = 68.66667 22 = 69 23 = 68.66667 24 = 68.66667 25 = 68.66667 26 = 69 27 = 69 28 = 69
```


**Program 6**

**Code:**

```r
library(recommenderlab)
library(ggplot2)
library(data.table)

df_data <-fread('data.csv')
df_data[ ,InvoiceDate :=as.Date(InvoiceDate)]

df_data[Quantity<=0,Quantity:=NA]
df_data[UnitPrice<=0,UnitPrice:=NA]
df_data <-na.omit(df_data)

setkeyv(df_data, c('StockCode', 'Description'))
itemCode <-unique(df_data[, c('StockCode', 'Description')])
setkeyv(df_data, NULL)

df_train_ori <-dcast(df_data, CustomerID ~StockCode, value.var ='Quantity',fun.aggregate = sum, fill=0)

CustomerId <-df_train_ori[,1]

df_train_ori <-df_train_ori[,-c(1,3504:3508)]

for (i in names(df_train_ori))
  df_train_ori[is.na(get(i)), (i):=0]

df_train <-as.matrix(df_train_ori)
df_train <-df_train[rowSums(df_train) >5,colSums(df_train) >5]
df_train <-binarize(as(df_train, "realRatingMatrix"), minRatin =1)

which_train <-sample(x =c(TRUE, FALSE), size =nrow(df_train),replace =TRUE, prob =c(0.8, 0.2))
y <-df_train[!which_train]
x <-df_train[which_train]

recommender_models<-recommenderRegistry$get_entries(dataType="binaryRatingMatrix")
recommender_models$IBCF_binaryRatingMatrix$parameters

method <- 'IBCF'
parameter <-list(method ='Jaccard')
n_recommended <-5
n_training <-1000
recc_model <-Recommender(data = x, method = method, parameter = parameter)
model_details <-getModel(recc_model)

recc_predicted <-predict(object = recc_model, newdata=y,n = n_recommended, type="topNList")

as(recc_predicted,"list")[1:5]

user_1<-CustomerId[as.integer(names(recc_predicted@items[1]))]

vvv <-recc_predicted@items[[1]]
vvv <-rownames(model_details$sim)[vvv]
itemCode[vvv]
```

**Output:**

```
$k
[1] 30

$method
[1] "Jaccard"

$normalize_sim_matrix
[1] FALSE

$alpha
[1] 0.5
$`1`
[1] "20724" "20723" "23204" "22355" "22697"

$`6`
[1] "22697" "20972" "72709" "22057" "37450"

$`17`
[1] "22383" "20723" "20725" "22355" "20727"

$`25`
[1] "22261" "47590A" "22961" "84970L" "23243"

$`28`
[1] "22386" "20723" "20724" "23203" "22411"
   StockCode                     Description
1:     20724     RED RETROSPOT CHARLOTTE BAG
2:     20723        STRAWBERRY CHARLOTTE BAG
3:     23204     CHARLOTTE BAG APPLES DESIGN
4:     22355       CHARLOTTE BAG SUKI DESIGN
5:     22697 GREEN REGENCY TEACUP AND SAUCER
```
