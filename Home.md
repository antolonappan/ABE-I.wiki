# **ABE-I**: _Automated Blackhole Explorer_ 
GADGET is a cosmological N-body simulation code used for various Cosmological and Astrophysical simulations. These scripts use Massive Black-Hole II simulation data based on GADGET 3  to find BHs and all the gas particles around its 25Kpc range. This is not the final stage of code development, as it has been in the developing stage since the beginning, trying to reduce the time of computation. I have explained briefly about all stages of development in the page [256 days to 6 days](https://github.com/antolonappan/Automated-Black-Hole-Explorer-from-GADGET-2/wiki/256-days-to-6-days). And it's still developing.
* Benchmark of execution is based on 8 Core Intel Xeon machine.
* Data Volume = 1TB
* No of Data files = 1024

# CatalogueMaker_MPI.py
This code creates following pickle files:

*Version 1*

1. **data.p** : Python dictionary, keys are BH IDs, and the corresponding values are NumPy array having the gas position, internal energy, smoothing length and density.

2. **mass.p** : Python dictionary, keys are BH IDs and the corresponding values are their mass.

3. **bh_cat.p** : Python array having BH IDs and their position.

4. **snap_cat.p** : Python dictionary, keys are the filenames and corresponding values are the array of BH IDs in that files.

*Version 2*

 5. **acc.p** : Python dictionary, keys are BH IDs and the corresponding values are their accretion rate.

Estimated processing time is 2 hrs 15 mins. 

No MPI load balancing is implemented in this code, so no. of cores must be multiple of 2.

Use `-M` flag as an argument in the terminal for mass cut-off.

# Combiner.py
[CatalogueMaker_MPI.py]() dumps the above-specified files from each core, separately. Running this code would combine these files into four single pickle files, as mentioned above. The dumps will be deleted after combining. 

# CatalogueAnalyser_MPI.py

The algorithm is to read a single file and iterate bh_cat and find which black hole has gas particles in this file, then update data of that black hole in data.p and then continue to the next file. In this script, MPI load balancing is implemented, so it can run for any no. of cores. See MPI implementation [here](https://github.com/antolonappan/Automated-Black-Hole-Explorer-from-GADGET-2/blob/master/CatalogueAnalyser_MPI.py). Updated data will be saved after the execution. Estimated processing time for 5000BHs is 10hrs whereas, for 76000BHs it takes up to 6 days. See [Logs](https://github.com/antolonappan/Automated-Black-Hole-Explorer-from-GADGET-2/wiki/Logs) for detailed run logs.

*Version 2*
Also saves acc.p which is the BH accretion rate.
# Mapper.py

This is a module written using B spline kernel, to create maps of BHs in the data.p. See two BH maps:

![](https://github.com/antolonappan/Automated-Black-Hole-Explorer-from-GADGET-2/blob/master/9223372040204145443.png)
![](https://github.com/antolonappan/Automated-Black-Hole-Explorer-from-GADGET-2/blob/master/9223372042024346737.png)

Usage:

`from mapper import map`

`mapdata = data[i]`

`mapdata = numpy.delete(mapdata, [4], axis=1)`

The arrays 2,3,4 are the 3D position of BH, so to make 2D maps one should remove an axis where the line of sight is considered.

`M = map(mapdata)`

`M.mapper(i)`

Here `i` is the BH ID.

# MvsL.py
This code is used for finding the average Luminosity of gas particles around BH(feedback). It saves MvsL.dat in which the first row is Mass of BH and second row is the corresponding average luminosity

# Bin.py
Using MvsL.dat, bin.py can sort mass and luminosity in user-defined bins. The average on each bin can reveal the correlations. The output is a scatter plot of Mass vs. Luminosity, along with the Pearson product-moment correlation coefficient. 