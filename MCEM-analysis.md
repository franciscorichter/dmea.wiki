
# Introduction

The MCEM procedure described in this report (add link)... We can see in this page (add link) that the extinction rate is the one...

## How the MCEM iterations looks like? 

for the tree number seven we hace the following table (add table).

## Ok, the estimations for $\mu$ are biased and that makes 0 and atractor for extinction on the MCEM but... 

Even though 0 es an attractor for the EM iterations, it seems that the EM algorithm is doing a decent job on the first iterations. By the way, it is well known that although the EM algorithm might be slow in convergence, it hace the nice property of going fast to a close neighborhood of the optimal value in the beginning. So, just as an exercise we performed simulations taking the first iterations of the MCEM algorithm. 

### Exercise 1. 

We performed 157 simulations... 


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



### Exercise 2. 

We performed 560 simulations...


lambda:

```{r}
> summary(MLE[,1])
Min.    1st Qu.  Median    Mean    3rd Qu.    Max.    NA's 
0.4966  0.6943   0.7783    0.8040  0.8850     2.0050   0 
```

mu: 

```{r}
> summary(MLE[,3])
Min. 1st Qu.  Median    Mean 3rd Qu.    Max.    NA's 
0.0361  0.0745  0.0900  0.0962  0.1092  0.3385   0 
```

K: 

```{r}
> summary((MLE[,1]-MLE[,3])/MLE[,2])
Min.    1st Qu.  Median   Mean    3rd Qu.    Max.    NA's 
25.83   36.75    38.78    38.62   40.61      46.16    0
```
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