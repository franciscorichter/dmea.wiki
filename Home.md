![](https://github.com/franciscorichter/Images/blob/master/pizarra2.png)


# How macro-evolution works?


On this project we build a general framework, aiming to have a better understanding of how macro-evolution works. To do that we consider the following tools:

* We can re-write the complex stochastic differential equations of macro-evolution dynamics as a combination of coupled GLMs.
* The fact that we typically does not observe extinct species is treated as a missing data problem, using an EM algorithm to study it.
* Since the conditional expectation needed on the E-step is really hard to be calculated (if not impossible) we approximate it, using a Monte Carlo approach.
* The Monte Carlo sampling comes from an efficient but approximated sampling method, so an importance sampling implementation would eventually help.
* On the intent on sampling trees we are dealing with trans-dimensional spaces, this might be a problem to focus on.