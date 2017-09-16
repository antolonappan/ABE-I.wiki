# Automated Black Hole Explorer from GADGET-2 
These scripts use GADGET 2 simulation data to find BHs and all gas particles around the 25Kpc range. This is not the final stage of code development, as it has been in the developing stage since the beginning, trying to reduce the time of computation. I explained briefly about all stages of developments in the page [256 days to 5 days](https://github.com/antolonappan/Automated-Black-Hole-Explorer-from-GADGET-2/wiki/256-days-to-5-days). And it's still developing.
### Benchmark of execution is based on 8 Core Intel Xeon machine.
### Data Volume = 1TB
### No of Data files = 1024
### Approx. No of BHs(without mass cut-off) ~ 76000

# CatalogueMaker_MPI.py
This code produces 4 pickle files:

1. **data.p** : Python dictionary, keys are BH IDs, and the corresponding values are numpy array having the gas position, internal energy, smoothing length and density.

2. **mass.p** : Python dictionary, keys are BH IDs and the corresponding values are their mass.

3. **bh_cat.p** : Python array having BH IDs and their position.

4. **snap_cat.p** : Python dictionary, keys are the filenames and corresponding values are the array of BH IDs in that files.

Estimated processing time is 2 hrs 15 mins. 

No MPI load balancing is implemented in this code, so no. of cores must be multiple of 2.

Use `-M` flag as an argument in the terminal for mass cut-off.

# Combiner.py
[CatalogueMaker_MPI.py]() dumps separate above specified files from every cores. Running this code combines all those separate files to single file and delete the dumps.

# CatalogueAnalyser_MPI.py

The simple algorithm is that, read a single file and iterate bh_cat and find which black hole has gas particles in this file, then update data of that black hole in data.p then continue for the next file. For this script MPI load balancing is implemented, so it can run for any no. of cores. See MPI implementation [here](https://github.com/antolonappan/Automated-Black-Hole-Explorer-from-GADGET-2/blob/master/CatalogueAnalyser_MPI.py). Updated data will be saved after finishing the runs. Estimated run time for 5000BHs is 10hrs whereas for 76000 it may take 6 days


