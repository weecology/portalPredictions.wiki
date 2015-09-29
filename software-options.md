I thought it would be a good idea to list some options for software packages we could use.

Here's a list of packages that might do the kind of state space modeling we'd want:

* **mistnet** plus a particle filter
  * Advantages: automatically 
  * Disadvantages: we'd have to write the particle filter ourselves
* a custom model in **[Stan](http://mc-stan.org)**
  * Advantages: highly efficient MCMC, flexibility to put whatever we want in the likelihood
  * Disadvantages: we have to write the whole likelihood function in Stan code. Also, MCMC might not be the best tool for long time series (particle filters might be better).
* **pomp**
  * Advantages: can write the model in R or C, many built-in fitting methods (SMC, PMCMC, ABC, etc.)
  * Disadvantages: most included methods need to use Monte Carlo methods for all aspects of inference; can't always add shortcuts by marginalizing things out
* **KFAS** ?
* **INLA** ?

Here's a list of packages that do state space modeling that I think we can rule out for one reason or another:

* **MARSS** assumes Gaussian errors