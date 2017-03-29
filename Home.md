![](https://github.com/franciscorichter/Images/blob/master/pizarra2.png)


# Towards a very general mathematical framework to discover the drivers of biodiversity 


On this project we build a general framework, aiming to have a better understanding of how macro-evolution works. To do that we consider the following tools:

* We can re-write the complex stochastic differential equations of macro-evolution dynamics as a combination of coupled [GLMs](https://github.com/franciscorichter/Images/blob/master/Reports and presentations/Report_FranciscoRichter.pdf) and [Hgitli](https://github.com/franciscorichter/dmea/wiki/How-good-is-the-last-step-of-the-MCEM-procedure%3F). 
* The fact that we typically does not observe extinct species is treated as a missing data problem, using an [EM algorithm](http://rpubs.com/franciscorichter/247263) to study it.
* Since the conditional expectation needed on the E-step is really hard to be calculated (if not impossible) we approximate it, using a [Monte Carlo](http://rpubs.com/franciscorichter/230616) approach.
* The Monte Carlo sampling comes from an efficient but approximated sampling method, so an [Importance sampling](https://github.com/franciscorichter/dmea/wiki/Importance-sampling) implementation would eventually help.


