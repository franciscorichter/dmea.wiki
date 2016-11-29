In order to analyze the convergence of the proposed [MCEM algorithm](http://rpubs.com/franciscorichter/230616) we perform the following experiment:

1. Simulate 1000 phylogenetic trees, calculate the complete-tree mle for each of them,  and drop extinct species,
2. Reconstruct 100 trees for each observed tree simulated in step 1 using their corresponding complete-tree mle parameter, and calculate the MLE as described [here](https://github.com/franciscorichter/Images/blob/master/mlesetoftrees/rR4.pdf).

To visualize the results on the described simulation we plot, for each parameter, the value of the complete-tree MLE versus the MLE calculated on step 2. 




![Lambda](https://github.com/franciscorichter/Images/blob/master/howgoodisthelastiteration/lambda.png)

![beta](https://github.com/franciscorichter/Images/blob/master/howgoodisthelastiteration/beta.png)

![mu](https://github.com/franciscorichter/Images/blob/master/howgoodisthelastiteration/mu.png)


Looking at the histograms we can see that the estimations for the reconstructed trees for both lambda and beta are actually unbiased whereas the estimations of mu are biased to the left. 


### Code

The code, computing times, and details of this method can be revised [here](http://rpubs.com/franciscorichter/231599).