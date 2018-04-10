A [numerical analysis](https://drive.google.com/drive/folders/1k1iujB9-_miu1I5Wjbr66egJWwwmTVkJ?usp=sharing) shows that the likelihood of a tree is highly correlated to its dimension. That suggest that an straight-forward MCEM algorithm is nor appropriated. Options to take into account the trans dimensionality are 

* Reversal jump MCMC (?)
* Taking account dimensions on the optimization [link]

[This report](http://rpubs.com/franciscorichter/281379) shows that if we fix the dimension then the MCEM algorithm converges. Caveat: initial parameters are difficult to find for a fixed dimension. 

Moreover, the reconstruction algorithm is an approximation of the real algorithm, that means that an importance sampling correction is needed, however, due to the curse-of-dimensionality, only one tree takes most of the importance. One proposition is to split the markov chain in smaller parts and make importance on different parts of the tree. Then we would decrease dimensions and be able to apply importance sampling. 