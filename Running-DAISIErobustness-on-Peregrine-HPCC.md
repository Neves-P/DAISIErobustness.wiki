`DAISIErobustness` has been designed with users at the University of Groningen in mind, thus it contains accessory R and shells scripts to facilitate the use with the Peregrine HPCC. Nonetheless, this functionality should be relatively easy to port to similar HPCCs using SLURM or similar job schedulers.

## Obtaining Peregrine Access and logging in.
If you are a user at the University of Groningen but don't yet have access to the computing cluster, you can find information on how to obtain access [here](https://wiki.hpc.rug.nl/peregrine/introduction/policies).
For details on how to login to the cluster, please see [here](https://wiki.hpc.rug.nl/peregrine/connecting_to_the_system/connecting).

## First setup and installation
If you have never used R on Peregrine, you should first run it interactively and manually install a package, so that your personal R library directory is automatically created. To do so, first login and run the following two lines on your console to start up R.
```bash
module load R
R
```
Then, once R is open, install the `remotes` package by running:
``` R
install.packages("remotes")
```


### Useful links

[Peregrine documentation](https://wiki.hpc.rug.nl/peregrine/start)