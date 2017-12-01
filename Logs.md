# Logs: Status of the Process
Here are the logs of a recent run. CatalogueMaker_MPI.py and CatalogueAnalyser_MPI.py separately log informations.
CatalogueMaker_MPI.py logs the name of finished snapshot along with total no. of BHs in that file and no. of BHs selected for analysis(cut-off mass) in process.log. CatalogueMaker_MPI.py creates log files from every node.

**Following are the logs of CatalougeAnalyser_MPI.py**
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

After completing the searching, it will send the dictionary to root and wait for the next iteration to begin at the root.

![](https://github.com/antolonappan/Automated-Black-Hole-Explorer-from-GADGET-2/blob/master/wiki_images/13.png)