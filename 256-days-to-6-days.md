# Welcome to the Automated Black Hole Explorer from GADGET-2: Reducing computation time!
### I developed these codes for finding all black holes in GADGET 2 simulation box, also to explore the gas particles and its properties around the 25Kpc radius of each BH. There are multiple versions of codes, which are explained below:

# Automated.py: Serial computation
On an average, there are 70,000 BHs in a single snapshot(z=1) of Gadget simulation. A single snapshot has 1024 files sizing 1TB of data.This code will explore the data in a serial computation mode.

# Automated_MPI_1/2.py: Parallel Computation
These 1024 files are the parallel dumps from different nodes, so it's not required all gas particles near to a BH can be found in a single dump of the snapshot. It means, for getting complete gas particles, we need to run a for loop through 1024 files. so total iteration will go beyond 7 billion. So if this code is running in 1024 node cluster, it will take approximately 23Hrs to complete the computation.

`$mpiexec -n 4 python Automated_MPI_1.py -v`

`-v`: This flag is for verbose

# Automated_MPI_3.py: Guessing Algorithm.
`$mpiexec -n 4 python Automated_MPI_3.py -v -M 10e6 -g`

We don't really want to look every black hole because few of them are isolated or less massive, so a mass cut-off will reduce no of black holes. 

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
Guessing algorithm will be helpful to reduce my problem to half of its entire computation time. But still, it's huge. The main computation time is consumed by analyzing 1024 files 70000+ times, so it can be solved if its split into two different codes. First make catalogues having black holes and it's position and an another one with snap file name and black holes in those files. Then rather than iterating 1024 files over every black hole, iterate black holes on every files. There by reducing 7 billion I/O reads to 1024 I/O reads

# CatalougeMaker_MPI.py
This code saves all black hole and its surrounding gas particle information in a data file. Also, it saves a black hole catalog having its position and ID.

# CatalougeAnalyser_MPI.py
This code read a snapfile and search for particles associated with black holes in the catalog if it found particles, the data saved by [CatalougeMaker_MPI.py](https://github.com/antolonappan/Automated-Black-Hole-Explorer-from-GADGET-2/wiki#catalougemaker_mpipy) will be updated.
