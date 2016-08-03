This page describes the technical implementation and the choices that have been made. 

# Hyperparameter search
Mcfly currently performs a random search over the hyper parameter space (see the section in the user manual about which hyperparameters are tuned).
We chose to implement random search, because it's simple and fairly effective.
We considered some alternatives:
* Bayesian optimization with Gaussian processes, such as [spearmint](https://github.com/HIPS/Spearmint): are not usable for a mix of discrete (e.g. number of layers) and continious hyperparameters
* Tree of Parzen Estimator (TPE, implemented in [hyperopt](http://hyperopt.github.io/hyperopt/) ) is a Bayesian optimization method that can be used for discrete and conditional hyperparameters. Unfortunately, hyperopt is not actively maintained and the latest release is not python 3 compatible. (NB: the package [hyperas](https://github.com/maxpumperla/hyperas) provides a wrapper around hyperopt, specifically for Keras)
* [SMAC](http://www.cs.ubc.ca/labs/beta/Projects/SMAC/) is a hyperparameter optimization method that uses Random Forests to sample the new distribution. We don't use SMAC because the python package depends on a Java program (for which we can't find the source code).

If you are interested in the different optimization methods we recommend the following readings:
* Bergstra, James S., et al. "Algorithms for hyper-parameter optimization." _Advances in Neural Information Processing Systems_. 2011. ([link](https://papers.nips.cc/paper/4443-algorithms-for-hyper-parameter-optimization.pdf))
* Hutter, Frank, Holger H. Hoos, and Kevin Leyton-Brown. "Sequential model-based optimization for general algorithm configuration." _International Conference on Learning and Intelligent Optimization_. Springer Berlin Heidelberg, 2011. ([link](http://www.cs.ubc.ca/labs/beta/Projects/SMAC/papers/11-LION5-SMAC.pdf))
* Eggensperger, Katharina, et al. "Towards an empirical foundation for assessing bayesian optimization of hyperparameters." _NIPS workshop on Bayesian Optimization in Theory and Practice_. 2013. ([link](http://aad.informatik.uni-freiburg.de/papers/13-BayesOpt_EmpiricalFoundation.pdf))
* [Blogpost](http://www.argmin.net/2016/06/20/hypertuning/) by Ben Recht
* [Blogpost](http://blog.turi.com/how-to-evaluate-machine-learning-models-part-4-hyperparameter-tuning) by Alice Zheng