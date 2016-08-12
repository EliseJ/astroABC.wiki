In this simple example we compare standard MCMC techniques with ABC. In order to highlight the difference between the two and the relevance of any assumptions we have chosen a very simple physical experimental where data has been taken from a pendulum experiment measuring the period of the pendulum and trying to infer the length of the pendulum and the value for the gravitational constant, g. We assume that this experiment was conducted in a noisy laboratory which adds some non-Gaussian noise to the measurements.

 We have a dataset of measured periods for the pendulum and we also have a simulation method where we can replicate the non-Gaussian noise, however we do not have a way of analytically accounting for this noise in any likelihood.
We will also make use of the standard formula

\tau = \sqrt{\frac{L}{g}}
