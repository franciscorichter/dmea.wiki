MCEM simulations can be found [here](http://rpubs.com/franciscorichter/247263)

******************
# Introduction

The MCEM procedure described in [this report](http://rpubs.com/franciscorichter/230616) has a strong potential to be an efficient and general approach, however, as an approximation, it has some pros and cons which are important to analyze. 

A [previous experiment](https://github.com/franciscorichter/dmea/wiki/How-good-is-the-last-step-of-the-MCEM-procedure%3F) showed that although lambda and beta are unbiased and nice estimators, mu is slightly biased. In order to analyze the consequences of this on the whole framework we will have a look on the MCEM algorithm in action. 

For all the experiment below please keep in mind that the parameters used for the simulations were always lambda  = 0.8, mu = 0.1, K = 40 under the [diversity-dependence model](http://rpubs.com/franciscorichter/229941).

 
## How the MCEM iterations looks like? 

For the tree 7 (seed=7) we have the following table

| EM iteration | lambda | mu    | K      |
|--------------|--------|-------|--------|
| 1            | 4.000  | 1.000 | 17.143 |
| 2            | 0.805  | 0.136 | 31.580 |
| 3            | 0.783  | 0.080 | 37.704 |
| 4            | 0.685  | 0.075 | 39.200 |
| 5            | 0.616  | 0.071 | 39.798 |
| 6            | 0.581  | 0.066 | 39.888 |
| 7            | 0.584  | 0.062 | 39.323 |
| 8            | 0.531  | 0.058 | 40.144 |
| 9            | 0.561  | 0.053 | 38.961 |
| 10           | 0.543  | 0.050 | 39.080 |
| 11           | 0.521  | 0.046 | 39.228 |
| 12           | 0.530  | 0.043 | 38.645 |
| 13           | 0.529  | 0.040 | 38.370 |
| 14           | 0.506  | 0.037 | 38.920 |

What is happening here?. Well, if we keep iterating we will end with an extinction rate of zero and a small speciation rate. The smaller mu is, the less 'missing species' will simulate the reconstruction, and the next mu will be even smaller. 

Even though this is just one example (1 tree) and no general conclusions can be taken from it, if we 'play' a little bit with the functions `phyl_sim` `rec_phyl` and `em_phylo` we will quickly realize that this is a common behavior in our framework...


## Ok, the estimations for $\mu$ are biased and that makes 0 an attractor for extinction rate on the MCEM, but... 

Even though 0 es an attractor for the EM iterations, it seems that the EM algorithm is doing a decent job on the first iterations. 

By the way, it is well known that although the EM algorithm might be slow in convergence, it have the nice property of going fast to a close neighborhood of the optimal value during the first iterations. So, just as an exercise we performed simulations taking the first iterations of the MCEM algorithm. 

### Exercise 1.

1. We performed 157 simulations of trees and drop extinct species
2. We run an 1-iteration EM algorithm, with 100 reconstructed trees on the monte-carlo simulation, and we store that value as the MLE. 

The summaries of the parameters are described below:

lambda:

```{r}
> summary(MLE[,1])
Min.    1st Qu.  Median   Mean    3rd Qu.  Max.    NA's 
0.5230  0.7241   0.8076   0.8414  0.9040   2.9600   0 
```

mu: 

```{r}
> summary(MLE[,3])
Min.    1st Qu.  Median   Mean    3rd Qu.   Max.    NA's 
0.0392  0.0689   0.0862   0.0993  0.1089    1.0550   0 
```

K: 

```{r}
> summary((MLE[,1]-MLE[,3])/MLE[,2])
Min.    1st Qu.  Median    Mean    3rd Qu.    Max.    NA's 
14.48   36.91    38.65     38.53   41.01      47.39    0 
```



### Exercise 2. (500 trees)

1. We performed 560 simulations of trees and drop extinct species
2. we run an 2-iteration EM algorithm, with 500 reconstructed trees each iteration, and we store the second iteration value as the MLE. 



lambda:

```{r}
> summary(MLE[,1])
Min.    1st Qu.  Median    Mean    3rd Qu.    Max.    NA's 
0.4966  0.6943   0.7783    0.8040  0.8850     2.0050   0 
```

mu: 

```{r}
> summary(MLE[,3])
Min.    1st Qu.  Median   Mean    3rd Qu.  Max.    NA's 
0.0361  0.0745   0.0900   0.0962  0.1092   0.3385   0 
```

K: 

```{r}
> summary((MLE[,1]-MLE[,3])/MLE[,2])
Min.    1st Qu.  Median   Mean    3rd Qu.    Max.    NA's 
25.83   36.75    38.78    38.62   40.61      46.16    0
```

### Discussion 


Even though we do not reach convergence on the MCEM algorithm it is pretty surprising that the results for the second iteration of the MCEM expressed on exercise 2 are as good as, or slightly better than, the ones obtained on [previous results](http://rspb.royalsocietypublishing.org/content/early/2011/10/12/rspb.2011.1439) (see Table 1). Moreover, this is a general model with the potential to be used in a big variety of biological problems. 

The computational times is something pending on this analysis. 



### The code

The code used for this exercise is the one below, 

```{r}
MLE = matrix(nrow=1000,ncol=3)
RP = matrix(nrow=1000,ncol=3)
init = c(4,0.175,1)
for(j in 1:1000){
  print(j)
  st = sim_phyl(seed = round(runif(1,0,j*100)))
  p <- subplex(par = c(8,0.175,0.9),fn = llik,n = st$n, E = st$E, t = st$t)$par
  RP[j,] = p
  sit = drop.fossil(st$newick)
  sit = phylo2p(sit)
  parsis = EM_phylo(bt=sit$t,init_par = init,n_trees=500,n_it=2,printpar = F)
  MLE[j,]=parsis
}
```