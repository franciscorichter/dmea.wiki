In order to analyze the convergence of the proposed MCEM algorithm (add link) we perform the following experiment:

1. Simulate 1000 phylogenetic trees, calculate the complete-tree mle,  and drop extinct species
2. Reconstruct 100 trees for each observed tree simulated in 1. from the complete-tree mle parameter and calculate the MLE as described here (add link)

To visualize the results on the described simulation we plot, for each parameter, the value of the complete-tree MLE versus the MLE calculated on step 2. 




![Lambda](https://github.com/franciscorichter/Images/blob/master/howgoodisthelastiteration/lambda.png)

![beta](https://github.com/franciscorichter/Images/blob/master/howgoodisthelastiteration/beta.png)

![mu](https://github.com/franciscorichter/Images/blob/master/howgoodisthelastiteration/mu.png)


Looking at the histograms we can see that the estimations for the reconstructed trees for both lambda and beta are actually unbiased whereas the estimations of mu are biased to the left. 


### Code

```{r}
n_sim = 1000
n_trees = 100
MP = matrix(nrow=1000,ncol=3)
RP = matrix(nrow=1000,ncol=3)
setofweith = NULL
for(j in 1:1000){
  print(j)
  st = sim_phyl(seed=j)
  p <- subplex(par = c(8,0.175,0.9),fn = llik,n = st$n, E = st$E, t = st$t)$par
  RP[j,] = p
  sit = drop.fossil(st$newick)
  sit = phylo2p(sit)
  trees = vector('list',length=n_trees)
  for (i in 1:n_trees){
    rec = rec_tree(w=sit$t, pars=p)
    trees[[i]] = rec
  }
  pars = subplex(par = c(8,0.175,0.9),fn = llik_st , setoftrees = trees, impsam = FALSE)$par
  MP[j,] = pars
}
par_est_vis(P=MP,par=1,PR=RP)
par_est_vis(P=MP,par=2,PR=RP)
par_est_vis(P=MP,par=3,PR=RP)
```