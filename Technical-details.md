## Conditioning on minimum clade size

In order to ensure the generated islands have sufficient data for inference, all simulations are conducted by conditioning the number of independent colonisations to be at least 5. This is achieved by calling the relevant `DAISIE` simulation functions with the argument `cond = 5` 

## Simulation and likelihood constraints

Given the stochastic nature of the simulation models, and that given the very nature of these studies the properties of the simulated output are not known _a priori_, generated datasets may cause the maximum-likelihood estimation routine to fail due to numerical problems. Thus, whenever MLE of a given replicate, be it at the oceanic or novel stage, cannot successfully complete by non-convergence or due to an error (and assuming the error is recoverable), then the simulated data and/or MLE results of that replicate are discarded (saved for debugging purposes in objects prefixed by `failed_`, followed by the respective stage of the failure).