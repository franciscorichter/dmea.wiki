![](https://github.com/franciscorichter/Images/blob/master/pizarra2.png)


# Towards a very general mathematical framework to discover the drivers of biodiversity 


On this project we build a general framework, aiming to have a better understanding of how macro-evolution works. To do that we consider the following tools:

* We can re-write the complex stochastic differential equations of macro-evolution dynamics as a combination of coupled GLMs. [[see here](https://github.com/franciscorichter/Images/blob/master/Report_FranciscoRichter.pdf) or [here](https://github.com/franciscorichter/dmea/wiki/Complete-phylogenetic-tree-simulation-and-estimation)]
* The fact that we typically does not observe extinct species is treated as a missing data problem, using an EM algorithm to study it. [[e.g here](http://rpubs.com/franciscorichter/230616)]
* Since the conditional expectation needed on the E-step is really hard to be calculated (if not impossible) we approximate it, using a Monte Carlo approach.
* The Monte Carlo sampling comes from an efficient but approximated sampling method, so an importance sampling implementation would eventually help.


