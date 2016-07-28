# Time Series Graphs

## Neo4J DynaGraph (SocioPatterns.org)
* _Presented by Abhilash_
* Frame is a snapshot. Points to next snapshot, and all vertices and edges in the same frame.
* Vertices and edges modeled as nodes in Neo4J
* Newo4J relations between edge, its source and sink vertex.
* Temporal indexing: Tree to help identify the snapshots within a given time range.
* Types of queries
 * Snapshots in a time range satisfying a graph property
 * Return all vertices that matches a given predicate in a given snapshot
 * Return a subgraph BFS 
* TODO:
 * Additional reading: Data and query model for TS graphs, Timeseries in Titan [AS]