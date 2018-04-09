<img src="https://github.com/antolonappan/ABE-I/blob/master/wiki_images/bh.png" width="1000" height="250">

***
# Intoduction

ABE was written for studying the co-evolution of the supermassive black holes with its host galaxies particularly looking at the effect of feedback from AGN. It uses Massive Black-Hole II simulation snapshots based on GADGET 3  to explore SBHs and its environment. Single redshift snapshot of this simulation is 1TB of size. The python scripts implemented with Message Passing Interface helps to handle the big data of MB II simulation snapshots.

***
# Publication
* will be added ... *

***
# Snapshot

The snapshot is the files saved during the execution of Gadget simulation. Snapshot is the picture of the simulated universe at a particular cosmic time. A single snapshot data comprises of 1024 files each sizing 1 GB. MB II simulation contains particles like Dark Matter, Black Holes(hereafter BH), gas particles, stars and so on. In one file of this snapshot, there will be on an average 70 BHs. But if you want to find gas particles around one of this BH within a certain range say 25Kpc, you need to look it into every other 1023 files. In the sense that, snapshot individual files are not complete for a particular space of simulation. As a whole, it is.

***
# ABE- I
Since it is required to deal with big data, ABE-I does it in different steps. First, it scans the entire data and saves what it needs, also catalog pieces of information about saved data. Next is a very aggressive computation. Using the saved information ABE-I analyses the entire data deeply, but this time it looks only where it wants to look. The three main scripts are:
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
***
# How to use ABE.
Clone this GitHub repository using,

`git clone https://github.com/antolonappan/ABE-I.git`

Apart from the above-mentioned scripts, you will find three more scripts, initial.py, abe.ini, and abe.sh. For making abe.sh executable use ``` chmod +x abe.sh```
## Manual mode
For running ABE in manual, one needs to edit abe.ini and run `initial.py`, after that run scripts in the order specified in section ABE-I.

### abe.ini
```ini
[inputs]
snapshot = /home/snapshot # snapshot directory path, 'don't' put '/' at the end.

[outputs]
root_dir = Runs           # Output folder name. If it doesn't exist, initial.py creates it

[misc]
box = 25                  # Selection range of gas particles in Kpc.
mass_cutoff = T           # 'T' For doing a mass cutoff, if 'F' ABE takes full BHs for analysis
cutoff_value = 1e7        # If mass_cutof is True then Specify the cutoff value here
no_of_cores = 4           # No of cores using for running ABE. Also, specify it in abe.sh
delete_dump = T           # If True ABE won't keep any dump files of data, bh_cat, snap_cat, mass, acc, lum 
bin = 0.2                 # Binning size in log10 scale.

[live]                    # This is part is edited by initial.py and other main programs. But if you are running 
                          # ABE without abe.sh then you need to specify the output and log directories here.
cat_mak_out = Runs/9-4-2018/out/CatMak
cat_anl_out = Runs/9-4-2018/out/CatAnl
dat_anl_out = Runs/9-4-2018/out/DatAnl
cat_mak_log = Runs/9-4-2018/log/CatMak
cat_anl_log = Runs/9-4-2018/log/CatAnl
dat_anl_log = Runs/9-4-2018/log/DatAnl
last_program = DataEditor.py
```
### initial.py

This script will do all initial setups for running ABE, it creates `root_dir` specified in abe.ini if it doesn't exist. Inside that folder, it further creates a folder with name as the date of running. It helps the user to identify the previous runs. If ABE is running multiple times in a day then it creates the folders with date+time as the name. It also edits abe.ini for specifying the outputs and logs directory which will be used by main scripts.

## Automated mode
Edit abe.ini before executing abe.sh
### abe.sh
This shell script automates the entire processes. All you have to do is specify No of Cores that you want to use.
for running abe.sh use  `./abe.sh` or `bash abe.sh`

# Logs: Status of the Process
Here are the logs of a recent run. CatalogueMaker_MPI.py and CatalogueAnalyser_MPI.py separately log informations.
CatalogueMaker_MPI.py logs the name of finished snapshot along with total no. of BHs in that file and no. of BHs selected for analysis(cut-off mass) in process.log. CatalogueMaker_MPI.py creates log files from every node.

# Following are the logs of CatalougeAnalyser_MPI.py
### snapshot.log
This is a shared single log file updated from every node. After finishing a snapshot analysis completely, nodes log the name of that finished snapshot here.

![](https://github.com/antolonappan/Automated-Black-Hole-Explorer-from-GADGET-2/blob/master/wiki_images/0.png)


### process0.log(logs by the root node)
Root do few things differently from other nodes. MPI load balancing, I/O processes and updating data are done by root only.

Computation begins...

![](https://github.com/antolonappan/Automated-Black-Hole-Explorer-from-GADGET-2/blob/master/wiki_images/01.png)

When it finds the particles which belong to the vicinity of a BH, it directly updates the data of that BH.

![](https://github.com/antolonappan/Automated-Black-Hole-Explorer-from-GADGET-2/blob/master/wiki_images/02.png)

After it finishes the searching, it receives the selection information of BHs and associated particles found by other nodes. And update data of those BHs, then it goes to the next file.

![](https://github.com/antolonappan/Automated-Black-Hole-Explorer-from-GADGET-2/blob/master/wiki_images/03.png)

### processn.log(logs by the nth node)
Child nodes receive data from the root and begin searching for particles.

![](https://github.com/antolonappan/Automated-Black-Hole-Explorer-from-GADGET-2/blob/master/wiki_images/11.png)

If it finds particles, it won't update the data, rather than it updates a dictionary with information of BHs and selected particle array index.

![](https://github.com/antolonappan/Automated-Black-Hole-Explorer-from-GADGET-2/blob/master/wiki_images/12.png)

After completing the searching, it will send the dictionary to root and wait for the next iteration to begin at 