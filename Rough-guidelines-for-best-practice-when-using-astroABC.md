

###Parallel settings
* For running in parallel there are three settings in astroABC:
 1. Running both the sampler and the simulation in serial (this is okay for testing but not recommended for computationally heavy tasks)
  2. Running the sampler in parallel using either mpi or mp. Use mpi for large jobs on several nodes e.g. on a cluster. mp for smaller jobs e.g. <16cores.
  3.  Running both the sampler and the simulation in parallel. In this case you have to use mpi for both the sampler and the simulation. So the simulation code should be set up to accept an MPI COMM or pool of nodes which it can run on.
If your simulation code is not parallel but is slow to run, I would recommend running the sampler using mpi.

**It is really important to note that if your simulation is outputting a file  (e.g. ascii or binary) then you need to append the core id to the file name.** Each core in an mpi run will overwrite the file if it has the same name. So at the end you will only see one output file rather than one from each core in the pool.


###Covariance 
* The normal perturbation kernel in astroABC has several choices for the particle covariance which can be used.
The options are: variance_method: 0 =Weighted covariance, 1=Filippi et al 2012, eq 12 & 13, 2=Simple variance estimate (Turner & Van Zandt 2012), 3=Leodoit_Wolf, 4=k-nn
In practice I have found the weighted covariance method (option 0) is the fastest. However if there are strong correlations between parameters and you are varying many parameters (>10) using the Nearest Neighbour (option 4) method will be the fastest.

If you think the correlation between the parameters is ~0 you can opt for using only a diagonal covariance matrix in the perturbation kernel using the "pert_kernel" setting. option 1 uses a diagonal covariance and option 2 uses the full covariance matrix with whatever method you specify  using "variance_method"  above.

###Tolerance 
* There are several tolerance level settings. tol_type:  linear,log, exp, const and a setting adapt_t: True/False for adaptive threshold setting
In practice I have found that the adapt_t: True setting performs the best. This setting over-rides the tol_type specified and uses a specified quantile level of the metric distances found in the previous iteration. The quantile level is fixed using "threshold" and the default is 75.
I have also found the exponential setting to run quite efficiently but over the adaptive threshold seems to work well.
