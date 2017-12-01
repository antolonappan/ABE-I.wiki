# Mapper.py

*Version 1*

This is a module written using B spline kernel, to create maps of BHs in the data.p. See two BH maps:

![](https://github.com/antolonappan/Automated-Black-Hole-Explorer-from-GADGET-2/blob/master/wiki_images/mapper.png)

Usage:

`from mapper import map`

`mapdata = data[i]`

`mapdata = numpy.delete(mapdata, [4], axis=1)`

The arrays 2,3,4 are the 3D position of BH, so to make 2D maps one should remove an axis where the line of sight is considered.

`M = map(mapdata)`

`M.mapper(i)`

Here `i` is the BH ID.

# gad_reader.py
This module reads the data structure from Simulation output(snapshots)