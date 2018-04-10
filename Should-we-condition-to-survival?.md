Two answer this research question we will initially use 2 approaches:

* apply DDD script to calculate the substraction:   The computational times used to calculate likelihood conditional to survival using DDD approach are [10 times](http://rpubs.com/franciscorichter/262967) slower than the likelihood calculation without survival. To see the applied changes on the likelihood using this approach please see [this script](https://github.com/franciscorichter/dmea/commit/8e8f95fff6c1989d20996fa92f442385d79ff820#diff-42ac7b15ea96bf55d0bf5ae2ffb44be4)



* [This exercise](http://rpubs.com/franciscorichter/262967) suggests that at least for mu=0.1 and mu=0.2 there should not be so much improvement doing it.

moreover, a later idea of conditional to the sum, that can be aproximated by a gamma was described numerically [here](http://rpubs.com/franciscorichter/378531)