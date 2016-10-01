# Graph input format
This page specifies proposed standard format for both normal graphs and property graphs.

* Adjacency List
   * this is file where each line is of the format, _src_ _sink1_ _sink2_ ... 

* Adjacency List with additional information for loading
   * this is file where each line of the format, _src,pid,sgid_ _sink1_ _sink2_ ... 
   * Any extra information required with sink?

* JSON format for property graphs
   * Json Format each line of file is of the format,     
     \[srcid, srcvalue, \[\[sinkid1, edgevalue1\], \[sinkid2, edgevalue2\] ... \]\] 