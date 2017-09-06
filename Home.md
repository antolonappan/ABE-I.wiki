# Welcome to the Automated Black Hole Explorer from GADGET-2: wiki!
### I developed this codes for finding all black holes in GADGET 2 simulation box, also to explore the gas particles and its properties around the 25Kpc radius of each BH. There are multiple versions of codes, which are explained below:

# Automated.py: Serial computation
On an average, there are 70,000 BHs in a single snapshot(z=1) of Gadget simulation. A single snapshot has 1024 files sizing 1TB of data.This code will explore the data in a serial computation mode.

# Automated_MPI_1/2.py: Parallel Computation
These 1024 files are the parallel dumps from different nodes, so it's not required all gas particles near to a BH can be found in a single dump of the snapshot. It means, for getting complete gas particles, we need to run a for loop through 1024 files. so total iteration will go beyond 7 billion. So if this code is running in 1024 node cluster, it will take approximately 23Hrs to complete the computation.

`$mpiexec -n 4 python Automated_MPI_1.py -v`

`-v`: This flag is for verbose

# Automated_MPI_3.py: Guessing Algorithm.
`$mpiexec -n 4 python Automated_MPI_3.py -v -M 10e6 -g`

We don't really want to look every black hole because few of them are isolated or less massive, so I put a mass cut-off

`-M`: If this flag is present code will only search for the black holes with the mass greater than 10e7 solar mass, which is the default cut-off value, the user can also specify cut-off value after this flag.

## Guessing Algorithm.
For an example, there are 67 black holes in a single snapshot dump, so for each black holes code need to search for gas particles in other 1023 dump files. Rather than going for this long loop, just read the data from the single dump file and guess which all black holes are incomplete.

`-g`: If this flag is present, the code will log info about incomplete BH surroundings and its filename.

![](https://github.com/antolonappan/Automated-Black-Hole-finder-from-GADGET-2-/blob/master/3Cxy.png)![](https://github.com/antolonappan/Automated-Black-Hole-finder-from-GADGET-2-/blob/master/3Nyz.png)

These are the plots of gas particle positions, the upper one is a not guessed BH, where as the below is a guess.

# Particlefinder.py

This code analyzes 1023 files and appends all found particle details with the previous data. This is not an automated code, so the user needs to specify the BH and its filename. Below is a corrected plot for above-guessed BH.
![](https://github.com/antolonappan/Automated-Black-Hole-finder-from-GADGET-2-/blob/master/3N_Cyz.png)


***

# Alternate Fast Algorithm

***
# Preliminary_catalouge_MPI.py
This code saves processed data, with two catalogues
1. BH catalogue: This data files contains information of BH unique ID, its position and the snapshot of 