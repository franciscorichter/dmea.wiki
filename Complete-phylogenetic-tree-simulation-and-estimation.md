# Phylogenetic tree simulation 

In order to test the capability in the estimation of the model parameters under 
 [this approach](http://rpubs.com/franciscorichter/229941) we perform two experiment. 


1. On the first experiment we simulate 1000 phylogenetic trees using `phyl_sim()` function on `dmea` package. Then we estimate parameters using the following expression
` subplex(par = c(8,0.175,0.9),fn = llik,n = st$n, E = st$E, t = st$t)$par`


2. On the second experiment simulate phylogenetic trees using `dd_sim` function from `DDD` package. Then we estimate MLE in the same way as experiment 1. 


## Experiment #1 

The table below shows estimations for different sets of trees with different parameters. The first 4 columns of the table shows the simulation parameters, the other columns corresponds to the 25, 50 and 75 percentiles of MLEs for each parameter.  


| lambda | K  | crown age | mu  |   |       | lambda |      |       | mu   |      |       | K     |        |
|--------|----|-----------|-----|---|-------|--------|------|-------|------|------|-------|-------|--------|
|        |    |           |     |   | 025th | 50th   | 75th | 025th | 50th | 75th | 025th | 50th  | 75th   |
|        |    |           |     |   |       |        |      |       |      |      |       |       |        |
| 0.8    | 40 | 5         | 0   |   | 0.71  | 0.87   | 1.04 | 0.00  | 0.00 | 0.00 | 31.20 | 39.09 | 440.16 |
|        |    |           | 0.1 |   | 0.76  | 0.92   | 1.11 | 0.07  | 0.10 | 0.13 | 22.23 | 32.65 | 65.39  |
|        |    |           | 0.2 |   | 0.80  | 0.96   | 1.28 | 0.13  | 0.19 | 0.26 | 12.74 | 31.76 | 83.12  |
|        |    |           | 0.4 |   | 1.05  | 1.23   | 1.55 | 0.27  | 0.36 | 0.44 | 7.00  | 17.61 | 30.58  |
|        |    |           |     |   |       |        |      |       |      |      |       |       |        |
|        |    | 10        | 0   |   | 0.68  | 0.79   | 0.87 | 0.00  | 0.00 | 0.00 | 39.63 | 40.98 | 43.92  |
|        |    |           | 0.1 |   | 0.71  | 0.86   | 0.98 | 0.09  | 0.10 | 0.12 | 37.11 | 39.52 | 42.01  |
|        |    |           | 0.2 |   | 0.78  | 0.91   | 1.05 | 0.18  | 0.20 | 0.23 | 34.08 | 38.13 | 43.32  |
|        |    |           | 0.4 |   | 0.87  | 1.01   | 1.20 | 0.37  | 0.41 | 0.46 | 18.32 | 30.13 | 42.13  |
|        |    |           |     |   |       |        |      |       |      |      |       |       |        |
|        |    | 15        | 0   |   | 0.69  | 0.77   | 0.87 | 0.00  | 0.00 | 0.00 | 39.58 | 40.00 | 41.03  |
|        |    |           | 0.1 |   | 0.72  | 0.80   | 0.91 | 0.09  | 0.10 | 0.11 | 38.72 | 39.89 | 40.98  |
|        |    |           | 0.2 |   | 0.78  | 0.84   | 0.96 | 0.18  | 0.20 | 0.22 | 38.29 | 40.25 | 41.93  |
|        |    |           | 0.4 |   | 0.79  | 0.90   | 1.00 | 0.38  | 0.40 | 0.43 | 31.40 | 37.38 | 43.89  |


A visual overview of this table is shown in the plots below

![](https://github.com/franciscorichter/Images/blob/master/complete%20phylo/lambda.png)
![](https://github.com/franciscorichter/Images/blob/master/complete%20phylo/K.png)
![](https://github.com/franciscorichter/Images/blob/master/complete%20phylo/mu.png)

## Experiment #2 

In the case of phylogenetic trees simulated using the `DDD` package we have the estimations on the table below

| lambda | K  | crown age | mu  |   |       | lambda |      |       | mu   |      |       | K     |        |
|--------|----|-----------|-----|---|-------|--------|------|-------|------|------|-------|-------|--------|
|        |    |           |     |   | 025th | 50th   | 75th | 025th | 50th | 75th | 025th | 50th  | 75th   |
|        |    |           |     |   |       |        |      |       |      |      |       |       |        |
| 0.8    | 40 | 5         | 0   |   | 0.71  | 0.87   | 1.04 | 0.00  | 0.00 | 0.00 | 31.20 | 39.09 | 440.16 |
|        |    |           | 0.1 |   | 0.76  | 0.92   | 1.11 | 0.07  | 0.10 | 0.13 | 22.23 | 32.65 | 65.39  |
|        |    |           | 0.2 |   | 0.80  | 0.96   | 1.28 | 0.13  | 0.19 | 0.26 | 12.74 | 31.76 | 83.12  |
|        |    |           | 0.4 |   | 1.05  | 1.23   | 1.55 | 0.27  | 0.36 | 0.44 | 7.00  | 17.61 | 30.58  |
|        |    |           |     |   |       |        |      |       |      |      |       |       |        |
|        |    | 10        | 0   |   | 0.68  | 0.79   | 0.87 | 0.00  | 0.00 | 0.00 | 39.63 | 40.98 | 43.92  |
|        |    |           | 0.1 |   | 0.71  | 0.86   | 0.98 | 0.09  | 0.10 | 0.12 | 37.11 | 39.52 | 42.01  |
|        |    |           | 0.2 |   | 0.78  | 0.91   | 1.05 | 0.18  | 0.20 | 0.23 | 34.08 | 38.13 | 43.32  |
|        |    |           | 0.4 |   | 0.87  | 1.01   | 1.20 | 0.37  | 0.41 | 0.46 | 18.32 | 30.13 | 42.13  |
|        |    |           |     |   |       |        |      |       |      |      |       |       |        |
|        |    | 15        | 0   |   | 0.69  | 0.77   | 0.87 | 0.00  | 0.00 | 0.00 | 39.58 | 40.00 | 41.03  |
|        |    |           | 0.1 |   | 0.72  | 0.80   | 0.91 | 0.09  | 0.10 | 0.11 | 38.72 | 39.89 | 40.98  |
|        |    |           | 0.2 |   | 0.78  | 0.84   | 0.96 | 0.18  | 0.20 | 0.22 | 38.29 | 40.25 | 41.93  |
|        |    |           | 0.4 |   | 0.79  | 0.90   | 1.00 | 0.38  | 0.40 | 0.43 | 31.40 | 37.38 | 43.89  |

# Conclusions 

Given this two experiments we can see that the estimations are quite accurate and unbiased. This allows us to go further and develop a method for the incomplete phylogenetic trees (without extinct species) with the confidence that the complete likelihood is working properly. 

# More results
For more results please see the tables on ![this report](https://github.com/franciscorichter/Images/blob/master/Report_FranciscoRichter.pdf)


https://github.com/franciscorichter/Images/blob/master/Report_FranciscoRichter.pdf

For updated simulations at 27th feb 2017 please see 

1. [For 100 simulations and almost all parameters and crown time](http://rpubs.com/franciscorichter/254056)
2. [For 10000 simulations and crown time 15 and all parameters](http://rpubs.com/franciscorichter/253675)