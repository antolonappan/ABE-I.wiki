<!-- .slide: style="text-align: left;"> --> 
<img src="https://github.com/antolonappan/ABE-I/blob/master/wiki_images/bh.png" width="1000" height="250">

***
### What is ABE-I? & How ABE-I works?


ABE-I uses Massive Black-Hole II simulation snapshots based on GADGET 3  to explore SBHs and its environment. Single redshift snapshot of this simulation is 1TB of size. For handling this big data and huge data when analyzing different redshift snapshot, ABE-I is written by implementing Message Passing Interface(MPI).The page [Main](https://github.com/antolonappan/ABE-I/wiki/Main) introduces briefly three main python scripts. Since it is required to deal with big data, ABE-I does it in different steps. First, it scans the entire data and saves what it needs, also catalog pieces of information about saved data. Next is a very aggressive computation. Using the saved information ABE-I analyses the entire data deeply, but this time it looks only where it wants to look. Algorithms of these scripts can be found in the ASCII format at the beginning of codes.[Modules](https://github.com/antolonappan/ABE-I/wiki/Modules) are the scripts for reading data and mapping BHs using B Spline Kernel.


***
### Publication
* will be added ...*
# Snapshot
The snapshot is the files saved during the execution of Gadget simulation. Snapshot is the picture of the simulated universe at a particular cosmic time. A single snapshot data comprises of 1024 files each sizing 1 GB. MB II simulation contains particles like Dark Matter, Black Holes(hereafter BH), gas particles, stars and so on. In one file of this snapshot, there will be on an average 70 BHs. But if you want to find gas particles around one of this BH within a certain range say 25Kpc, you need to look it into every other 1023 files. In the sense that, snapshot individual files are not complete for a particular space of simulation. As a whole, it is.

# ABE- I
ABE was written for studying the co-evolution of the supermassive black holes with its host galaxies particularly looking at the effect of feedback from AGN. The python scripts implemented with Message Passing Interface helps to handle the big data of MB II simulation snapshots. The three main scripts are:
- **CatalogMaker_MPI.py**
- **CatalogAnalyser_MPI.py**
- **DataAnalyser_MPI.py**

Other two python scripts which are used for formatting the outputs of main scripts are:

- **Combiner.py**
- **DataEditor.py**

## 1. CatalogMaker_MPI.py
See the detailed Flowchart [here](https://github.com/antolonappan/ABE-I/blob/master/Flowchart/CatalogMaker.pdf).

CatalogMaker reads the snapshot files iteratively and saves BHs and surrounded gas particles and its properties. It can also exclude BHs which has a lower mass specified by the user. It saves data in python pickle binary format. The outputs of CatalogMaker are explained below.

1.**data.p**: Python dictionary, keys are BH IDs, and the corresponding values are NumPy array having the gas position, internal energy, smoothing length and density.

2.**mass.p**: Python dictionary, keys are BH IDs and the corresponding values are their mass.

3.**bh_cat.p**: Python array having BH IDs and their position.

4.**snap_cat.p**: Python dictionary, keys are the filenames and corresponding values are the array of BH IDs in that files.

5.**acc.p**: Python dictionary, keys are BH IDs and the corresponding values are their accretion rate.

To Run this code use `mpiexec -n 8 python CatalogMaker_MPI.py`

### Combiner.py
The output of the CatalogMaker is dumped from every processor. If you use 8 processor for executing CatalogMaker then there will be 8 files for each of the above-listed files. So for combining it into a single file, you need to run `python Combiner.py`


## 2. CatalogueAnalyser_MPI.py
See the detailed Flowchart [here](https://github.com/antolonappan/ABE-I/blob/master/Flowchart/CatalogAnalyser.pdf).

CatalogAnalyser also reads snapshot files iteratively and for each file, it checks which black holes in *bh_cat.p* has gas particles inside. If it found particles then it updates data for that black holes in *data.p* and then continue to the next file. Updated data will be saved after the execution as *dataUpd.p*. Estimated execution time for 5000BHs is 10hrs whereas, for 76000BHs it takes up to 6 days.

To Run this code use `mpiexec -n 8 python CatalogAnalyser_MPI.py`

### DataEditor.py
DataEditor finds the temperature of the gas particles using internal energy and Electron abundance.Then it removes the internal energy and Electron abundance arrays from *dataUpd.p* and adds Temperature array and save it as *dataEdit.p*. 

## 3. DataAnalyser_MPI.py
See the detailed Flowchart [here](https://github.com/antolonappan/ABE-I/blob/master/Flowchart/DataAnalyser.pdf).

This Code uses dataEdt.p, mass.p, and acc.p, then sorts the BHs into user-defined bins. After sorting it finds the average luminosity of each BH, the same time it stacks the maps in the bins. use *mapper_v2.py* for determining luminosity maps. It saves two data file:

1.**stack.p**: Python dictionary, keys are bin nos and corresponding values are stacked map array

2.**tab.p**: Python dictionary, keys are bin nos and corresponding values are arrays. Each array has average luminosity, average mass, and average accretion of that bin
