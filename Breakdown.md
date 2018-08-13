So, here's the deal. Every year, the coaches of the football team for Very Fake High School are subjected to a lot of debate and lobbying from players and their parents over what position they should play. They've had enough. They decided they're going to let a smart computer decide positions for their players. 

They dug through their archives and found all of the characteristics and positions of their successful players. They conveniently had an Excel spreadsheet that they had been keeping for years. They employed my services to build them a predictive algorithm to relieve their position picking headache once and for all. Here's how that went:

I decided the programming language R would be a good fit for this problem. The first thing to do was to set the working directory on my PC and read in the data set. This was done with two lines of code:

`setwd("~/Data Science Projects/Football Team")`

`dataset <- read.csv('FootballTeam.csv')`

I then viewed the structure of the data set using the command: `str(dataset)`

The data set I received was pretty well configured. There were 7 independent variables (Height, Weight, Catch, Speed, Blocking, Tackling, and Throwing). The dependent variable, Position, had 10 different categories (QB, RB, FB, WR, TE, OL, DL, LB, CB, and S) representing all of the different positions. There was only a single change that needed to be made to the data set for it to be ready for analysis. The formatting for the Height variable needed to be changed from "##-##" format to an integer such that it reflected the number of inches. This was pretty easily done by executing the following:

`dataset$HT <- as.character(dataset$HT)`

`dataset$HTinches <- as.numeric(substr(dataset$HT,1,2))*12 + as.numeric(substr(dataset$HT, 4, 5))`

`dataset$HT <- dataset$HTinches`

`dataset <- dataset[,-9]`

I then viewed the summary to gain a better idea of the distribution of the variables in the data set using the command: `summary(dataset)`

I also wanted to get a better idea of the averages for the different variables by position. I used the command `aggregate(.~POS, data = dataset, FUN = 'mean')` to do such. This produced the following table:

![](https://raw.githubusercontent.com/josephdope/git_buckets/master/mean_table.PNG)

Based on this table, it appears that a lot of the positions are pretty easily separable by size. I decided to open up Tableau and plot the positions according to Height and Weight. 

![](https://raw.githubusercontent.com/josephdope/git_buckets/master/Player%20Size%20Viz.PNG)

It becomes evident that the positions tend to cluster based on their size. Based on the summary and visualization I've created, I believe there should be enough here to build a reliable predictive model. 

I decide a Random Forest model should do a good job of predicting for this one. I check to see if the required package is already installed and install it if it is not.

`if(!require(randomForest)){`
  `install.packages("randomForest")`
  `library(randomForest)`
`}`

The next step is to partition the data set into the training and test sets.

`n <- length(dataset[,1])`

`n1 <- floor(n*(.75))`

`n2 <- n - n1`

`train <- sample(1:n, n1)`

`training <- dataset[train,]`

`test <- dataset[-train,]`

Once that was completed, I created the model by training it on the training set.

`set.seed(123)`

`model1 <- randomForest(x = training[,-1], y = training[,1], ntree = 100)`

Using the model I just created, I then used the test set to make predictions on which position each player should be. 

`y_pred <- predict(model1, newdata = test)`

Now it's time to see how well the model performed.

`cm <- table(y_pred, test[,1])`

![](https://raw.githubusercontent.com/josephdope/git_buckets/master/ConfusionMatrix.PNG)

Not too bad! It looks like the model performed well with 95% accuracy! Now assigning positions will be no sweat!

