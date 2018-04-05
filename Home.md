<img src="https://github.com/antolonappan/ABE-I/blob/master/wiki_images/bh.png" width="1000" height="250">

***
### What is ABE-I? & How ABE-I works?
ABE-I uses Massive Black-Hole II simulation snapshots based on GADGET 3  to explore SBHs and its environment. Single redshift snapshot of this simulation is 1TB of size. For handling this big data and huge data when analyzing different redshift snapshot, ABE-I is written by implementing Message Passing Interface(MPI).The page [Main](https://github.com/antolonappan/ABE-I/wiki/Main) introduces briefly three main python scripts. Since it is required to deal with big data, ABE-I does it in different steps. First, it scans the entire data and saves what it needs, also catalog pieces of information about saved data. Next is a very aggressive computation. Using the saved information ABE-I analyses the entire data deeply, but this time it looks only where it wants to look. Algorithms of these scripts can be found in the ASCII format at the beginning of codes.[Modules](https://github.com/antolonappan/ABE-I/wiki/Modules) are the scripts for reading data and mapping BHs using B Spline Kernel.
***
### Publication
* will be added ...*