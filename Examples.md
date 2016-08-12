To use the astroABC sampler you need to provide:

- a data set 
- a way of creating a mock data set given input parameters from the sampler (a simulation model) 
- a distance metric method.

The following are some simple examples. Firstly the Gaussian and asymmetric Gaussian examples both demonstrate how to use astroABC and the code to run these can be found in the [examples] directory.

[examples]:https://github.com/EliseJ/astroABC/tree/master/examples

The pendulum and supernovae examples are two toy physical examples which compare standard MCMC and ABC approach and are meant as a teaching resource.


* [Multi-Gaussian](https://github.com/EliseJ/astroABC/blob/master/examples/multi-gaussian%20example.ipynb)
* [Asymmetric-Gaussian](https://github.com/EliseJ/astroABC/blob/master/examples/asymmetric-gaussian.ipynb)
* [Pendulum](https://github.com/EliseJ/astroABC/blob/master/examples/pendulum.ipynb)
* [Supernovae](https://github.com/EliseJ/astroABC/blob/master/examples/supernovae.ipynb)