A cretacean-era 1st idea to find init values

    find_init(wt=wt)

find_init <- function(wt){
  for (i in 4:10){
    for(j in 1:10){
      for(k in 1:10){
        mu=0.01+0.015*(k-1)
        pars=c(lambda,beta,mu)
        rec = dmea::rec_tree(wt=wt, pars=pars)
        print(rec$weight)
        if(rec$weight>0) print(pars)
      }
      beta = 0.001+0.005*(j-1)
    }
    lambda=0.1+0.15*(i-1)
  }
}
    