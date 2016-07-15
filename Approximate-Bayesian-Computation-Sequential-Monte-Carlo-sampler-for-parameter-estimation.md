![](https://github.com/EliseJ/astroABC/blob/master/abc_logo.001.jpeg)



## Features ##

- Parallel sampling using MPI or multiprocessing

- A Sequential Monte Carlo sampler following Beaumont et al. 2009

- A method for iterative adapting tolerance levels using the qth quantile of the distance for t iterations (Drovandi & Pettitt 2011)

- Scikit-learn covariance matrix estimation using Ledoit-Wolf shrinkage for singular matrices
In some cases the ABC proposal kernel uses covariance information between particles in the previous step to propose new weights for the current iteration. This covariance matrix must be inverted to be used in the kernel distribution function and many times this may be impossible due to numerical reasons e.g. the sample covariance matrix estimate may be singular or the values are very small and so finding the determinant using Numpy throws an error.
In this case we choose to evaluate the particle covariance metrix using scikit-learn's Ledoit-Wolf shrinkage.
This method minimizes the mean squared srror between the estimated and the real covariance matrix by finding the optimal shrinkage coefficient.[http://scikit-learn.org/stable/modules/covariance.html](http://scikit-learn.org/stable/modules/covariance.html)


- A module for specifying particle covariance using method proposed by Turner & Van Zandt (2012), optimal covariance matrix for a multivariate normal perturbation kernel (Filippi et al 2012) and a weighted covariance metric (Beaumont et al 2009)

- Restart files output frequently so an interrupted sampling run can be resumed at any iteration

- Output and restart files are backed up every iteration before new output is written

- User defined distance metric and simulation methods

- A module for specifying heterogeneous parameter priors

- A module for specifying a constant, linear, log or exponential tolerance level 
