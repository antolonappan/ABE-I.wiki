<img src="https://github.com/antolonappan/ABE-I/blob/master/wiki_images/home.png" width="1000" height="250">

***

GADGET is a cosmological N-body simulation code used for various Cosmological and Astrophysical simulations. These scripts use Massive Black-Hole II simulation data based on GADGET 3  to find BHs and all the gas particles around its 25Kpc range. This is not the final stage of code development, as it has been in the developing stage since the beginning, trying to reduce the time of computation. I have explained briefly about all stages of development in the page [256 to 6](https://github.com/antolonappan/Automated-Black-Hole-Explorer-from-GADGET-2/wiki/256-to-6). And it's still developing.
* Benchmark of execution is based on 8 Core Intel Xeon machine.
* Data Volume = 1TB
* No of Data files = 1024

# CatalogueMaker_MPI.py
This code creates following pickle files:

*Version 2*

1. **data.p** : Python dictionary, keys are BH IDs, and the corresponding values are NumPy array having the gas position, internal energy, smoothing length and density.

2. **mass.p** : Python dictionary, keys are BH IDs and the corresponding values are their mass.

3. **bh_cat.p** : Python array having BH IDs and their position.

4. **snap_cat.p** : Python dictionary, keys are the filenames and corresponding values are the array of BH IDs in that files.

5. **acc.p** : Python dictionary, keys are BH IDs and the corresponding values are their accretion rate.

Estimated processing time is 2 hrs 15 mins. 

No MPI load balancing is implemented in this code, so no. of cores must be multiple of 2.

Use `-M` flag as an argument in the terminal for mass cut-off.

# Combiner.py
[CatalogueMaker_MPI.py]() dumps the above-specified files from each core, separately. Running this code would combine these files into four single pickle files, as mentioned above. The dumps will be deleted after combining. 

# CatalogueAnalyser_MPI.py

The algorithm is to read a single file and iterate bh_cat and find which black hole has gas particles in this file, then update data of that black hole in data.p and then continue to the next file. In this script, MPI load balancing is implemented, so it can run for any no. of cores. See MPI implementation [here](https://github.com/antolonappan/Automated-Black-Hole-Explorer-from-GADGET-2/blob/master/CatalogueAnalyser_MPI.py). Updated data will be saved after the execution. Estimated processing time for 5000BHs is 10hrs whereas, for 76000BHs it takes up to 6 days. See [Logs](https://github.com/antolonappan/Automated-Black-Hole-Explorer-from-GADGET-2/wiki/Logs) for detailed run logs.

# DataAnalysis.py
This Code uses DataUpd.p, mass.p and acc.p, then sorts the BHs into user-defined bins. After sorting it finds the average luminosity of each BH, the same time it stacks the maps in the bins. use *mapper_v2.py* for determining luminosity maps. It saves two data file:

1.**stack.p**: Python dictionary, keys are bin nos and corresponding values are stacked map array

2.**tab.p**: Python dictionary, keys are bin nos and corresponding values are arrays. Each array has average luminosity, average mass, and average accretion of that bin

Using the codes in /plots and this data, one can plot data fits
![](https://github.com/antolonappan/Automated-Black-Hole-Explorer-from-GADGET-2/blob/master/wiki_images/da.png)