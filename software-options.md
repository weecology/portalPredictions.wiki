I (Dave) thought it would be a good idea to list some options for software packages we could use.  Right now, I'm leaning toward Stan or pomp if we don't need adaptive nonlinearities, or mistnet if we do.  If Stan is flexible enough for the models we're interested in, it could be orders of magnitude faster than pomp.  It looks like we'd run into limitations pretty fast with the other packages.

Here's a list of packages that might do the kind of state space modeling we'd want:

* **mistnet** plus a particle filter
  * Advantages: automatically 
  * Disadvantages: we'd have to write the particle filter ourselves
* a custom model in **[Stan](http://mc-stan.org)**
  * Advantages: highly efficient MCMC, flexibility to put whatever we want in the likelihood
  * Disadvantages: we have to write the whole likelihood function in Stan code. Need to restrict ourselves to tractable likelihoods. 
* **pomp**
  * Advantages: can write the model in R or C, many built-in fitting methods (iterated filtering, particle MCMC, approximate Bayesian computation, etc.). Can fit a larger range of models than Stan (e.g. continuous time population models with discrete numbers of interacting individuals)
  * Disadvantages: most included methods need to use Monte Carlo methods for all aspects of inference; can't always add shortcuts by marginalizing things out. Will probably be much slower than Stan for the class of models where they overlap
* **KFAS**
  * Advantages: *Possibly* simpler than Stan or pomp?
  * Disadvantages: limited formula interface?
* **INLA**
  * Advantages: No Monte Carlo needed, so possibly very efficient
  * Disadvantages: INLA is an approximation. [Need to "trick" the package into fitting the model](http://www.r-inla.org/faq#TOC-I-have-a-complicated-state-space-model-can-this-be-fitted-using-INLA-); same for [multinomial data](http://www.r-inla.org/faq#TOC-I-have-multinomial-data-but-I-cannot-find-the-multinomial-likelihood-isn-t-it-available-).

Here's a list of packages that do state space modeling that I think we can rule out for one reason or another:

* **MARSS** assumes Gaussian errors, which is basically incompatible with the rodent count data