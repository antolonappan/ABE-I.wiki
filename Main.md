# Snapshot
The snapshot is the files saved during the execution of Gadget simulation. Snapshot is the picture of the simulated universe at a particular cosmic time. A single snapshot data comprises of 1024 files each sizing 1 GB. MB II simulation contains particles like Dark Matter, Black Holes(hereafter BH), gas particles, stars and so on. In one file of this snapshot, there will be on an average 70 BHs. But if you want to find gas particles around one of this BH within a certain range say 25Kpc, you need to look it in every other 1023 files. In the sense, snapshot individual files are not complete for a particular space of simulation. As a whole, it is.

 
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