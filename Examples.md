
The following are some simple examples. The Gaussian example demonstrates how to use astroABC in serial or in parallel and the code to run this can be found in the [examples] directory.

If you have downloaded the repo you can run the multiGaussian example using

```
$> python gaussian.py gaussian_params.ini 
```

[examples]:https://github.com/EliseJ/astroABC/tree/master/examples

The pendulum and supernovae examples are two toy physical examples which compare standard MCMC and ABC approach and are meant as a teaching resource.


* [Multi-Gaussian](https://github.com/EliseJ/astroABC/blob/master/examples/multi-gaussian%20example.ipynb)
* [Supernovae](https://github.com/EliseJ/astroABC/blob/master/examples/supernovae.ipynb)
* [Pendulum](https://github.com/EliseJ/astroABC/blob/master/examples/pendulum.ipynb)


In general to use the astroABC sampler you need to provide:

- a data set  or summary statistic of the data set
- a forward simulation model of the data given input parameters from the sampler 
- a distance metric method.
