# Phylogenetic tree simulation 

The phylogenetic tree simulations consists on the following steps

1. Update parameters and calculate $s$ iqual to the sum of ...
2. Draw waiting time from exponential distribution with parameter $s$. Update current time
3. Repeat 1. and 2. until current time > crown time. 



![](http://latex.codecogs.com/gif.latex?L%28%5Ctheta%20%7C%20Y%29%20%3D%20%5Cdisplaystyle%5Cprod_%7Bi%7D%5EN%20-%5Csigma_i%28%5Ctheta%29%20e%5E%7B-%5Csigma_i%28%5Ctheta%29%20t_i%7D%20%5Cfrac%7B%5Crho_i%28%5Ctheta%29%7D%7B%5Csigma_i%20%28%5Ctheta%29%7D)

