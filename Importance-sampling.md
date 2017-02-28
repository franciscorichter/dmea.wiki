In order to correct the error on the sampling distribution of reconstructed phylogenetic trees we analyze the option to use an importance sampling technique. A description of the method and a simulation analysis can be founded on [this report](http://rpubs.com/franciscorichter/254018). 

From there we can conclude some important observations

1. Importance sampling is not giving more accurate estimations than the results with non-weighted likelihood. 
2. To simulate 10^5 reconstructions we take 5.5 hours. Rampal proposed that 10^9 reconstructions will give a decent amount of good trees, but it seems it would be an extremely expensive algorithm with no possibilities to escalate. 
3. The optimization of a complete sample for 10^5 reconstructions would take 2.5 hours apx. If we just take the 2 or 3 more significant trees we save the optimization time.
4. It is possible that the calculation of the importance weight is still not correct?. The relationship between the ltt statistic and importance weight is as expected though. 



