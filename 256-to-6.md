# Automated.py: Serial computation
On an average, there are 76,000 BHs in a single snapshot(z=1) of Gadget simulation. A single snapshot has 1024 files sizing 1TB of data.This code will mine the data in a serial computation mode.

# Automated_MPI_1/2.py: Parallel Computation
These 1024 files are the parallel dumps from different cores, so it's not required that all the gas particles near to a BH can be found in a single dump of the snapshot. It implies that to find all the gas particles corresponding to a BH, the code needs to search inside 1024 files, amounting to a total iteration beyond 7 billion. If the code is running in 1024 node cluster, it will take approximately 23hrs to complete the computation.

`$mpiexec -n 4 python Automated_MPI_1.py -v`

`-v`: This flag is for verbose

# Automated_MPI_3.py: Guessing Algorithm.
`$mpiexec -n 4 python Automated_MPI_3.py -v -M 10e6 -g`

Isolated or less massive BHs need not be considered so that a mass cut-off can be applied and hence reduce the no. of BHs to be searched. 

`-M`: If this flag is present, the code searches only for the black holes with the mass greater than 10e7 solar mass, which is the default cut-off value. 

The user can also specify cut-off value after this flag.

## Guessing Algorithm.
For an example, if there are 67 black holes in a single snapshot dump, for each black hole, the code needs to search for gas particles in the other 1023 dump files. Rather than going for this long loop, the incomplete BHs can be guessed while analyzing dump file.

`-g`: If this flag is present, the code will log information about incomplete BH surroundings and its filename.

![](https://github.com/antolonappan/Automated-Black-Hole-finder-from-GADGET-2-/blob/master/wiki_images/3Cxy.png)![](https://github.com/antolonappan/Automated-Black-Hole-finder-from-GADGET-2-/blob/master/wiki_images/3Nyz.png)

These are the plots of gas-particle positions: the one above is not a guessed BH, whereas the one below is a guessed BH.

# Particlefinder.py

This code analyzes 1023 files and appends all the found particle details with the previous data. This is not an automated code, so the user needs to specify the BH and its filename. Below is a corrected plot for above-guessed BH.
![](https://github.com/antolonappan/Automated-Black-Hole-finder-from-GADGET-2-/blob/master/wiki_images/3N_Cyz.png)


***
# Alternate Fast Algorithm
Guessing algorithm will be helpful to reduce the computation time to its half. But still, it's huge. The computation time is mainly consumed for analyzing 1024 files 70000+ times, so it can be reduced if the processes are split into two different codes. First, make catalogues having black holes and its position and another one with the snap file name and black holes in those files. Now instead of iterating 1024 files over every black hole, iterate black holes on every file, thereby reducing 7 billion I/O reads to 1024 I/O reads.

# CatalougeMaker_MPI.py
This code saves all black hole and its surrounding gas particle information in a data file. Also, it saves a black hole catalogue having its position and ID.

# CatalougeAnalyser_MPI.py
This code reads a snapfile and searches for particles associated with black holes given in the catalogue. If it finds particles, the data saved by [CatalougeMaker_MPI.py](https://github.com/antolonappan/Automated-Black-Hole-Explorer-from-GADGET-2/wiki#catalougemaker_mpipy) will be updated.

# MvsL.py
This code is used for finding the average Luminosity of gas particles around BH(feedback). It saves MvsL.dat in which the first row is Mass of BH and second row is the corresponding average luminosity

# Bin.py
Using MvsL.dat, bin.py can sort mass and luminosity in user-defined bins. The average on each bin can reveal the correlations. The output is a scatter plot of Mass vs. Luminosity, along with the Pearson product-moment correlation coefficient. 

# A Possible future idea
It's difficult but possible, to change the architecture of the code. If GPU is playing the game, then it's checkmate to CPU. The problem is in defining the rules of the game!.