This page lists implementations of the GraphBench kernels:

********************** BFS ***** SSSP **** PageRank *** TriangleCounting *** BC ***   
Grappa ************ done ***** done ******* done ****************************************  
Hadoop ************ done ******************* done ************* done ********************   
Green Marl ******** done ***** done ******* done ************* done ********************  
GraphLab ********** done ***** done ******* done ************* done ********************   
Giraph ************************* done ******** done ************* done ********** done ****  
Single-threaded *** done ***** done ******* done ************* done ********** done ****




# BFS
### Grappa
* Grappa-native BFS: [[https://github.com/uwsampa/grappa/blob/master/applications/nativegraph/bfs/bfs_queues.cpp]]
* Beamer-optimized BFS: [[https://github.com/uwsampa/grappa/blob/master/applications/nativegraph/bfs/bfs_beamer.cpp]]
* Vertex-centric BFS: [[https://github.com/uwsampa/grappa/blob/master/applications/graphlab/bfs.cpp]]

### Hadoop
[[https://github.com/uwsampa/graphbench/tree/master/Hadoop/BFS]]

### Green Marl
BFS is a primitive in Green Marl.

### GraphLab
GraphLab's SSSP implementation with unit weights works for BFS: [[https://github.com/graphlab-code/graphlab/blob/master/toolkits/graph_analytics/sssp.cpp]]

### Single-threaded
[[https://github.com/uwsampa/graphbench/blob/master/sequential/src/bfs_main.cpp]]

# Single-source shortest path

### Grappa
* Vertex-centric: [[https://github.com/uwsampa/grappa/blob/master/applications/graphlab/sssp.cpp]]

### GraphLab
[[https://github.com/graphlab-code/graphlab/blob/master/toolkits/graph_analytics/sssp.cpp]]

### Green Marl
[[https://github.com/stanford-ppl/Green-Marl/blob/master/apps/src/sssp.gm]]

### Single-threaded
[[https://github.com/uwsampa/graphbench/blob/master/sequential/src/sssp_main.cpp]]

### Giraph
[[https://github.com/apache/giraph/blob/release-1.0/giraph-examples/src/main/java/org/apache/giraph/examples/SimpleShortestPathsVertex.java]]

# PageRank
### Grappa
* Grappa-native: [[https://github.com/uwsampa/grappa/blob/master/applications/pagerank/pagerank.cpp]]
* Vertex-centric: [[https://github.com/uwsampa/grappa/blob/master/applications/graphlab/pagerank.cpp]]

### Hadoop
[[https://github.com/uwsampa/graphbench/tree/master/Hadoop/Pagerank]]

### GraphLab
[[https://github.com/graphlab-code/graphlab/blob/master/toolkits/graph_analytics/pagerank.cpp]]

### Green Marl
[[https://github.com/stanford-ppl/Green-Marl/blob/master/apps/src/pagerank.gm]]

### Single-threaded
[[https://github.com/uwsampa/graphbench/blob/master/sequential/src/pr_main.cpp]]

### Giraph
[[https://github.com/uwsampa/graphbench/blob/master/Giraph/Pagerank/PRComputation.java]]

# Triangle counting
### Hadoop
[[https://github.com/uwsampa/graphbench/tree/master/Hadoop/TriangleCounting]]

### GraphLab
[[https://github.com/graphlab-code/graphlab/blob/master/toolkits/graph_analytics/undirected_triangle_count.cpp]]

### Green Marl
[[https://github.com/stanford-ppl/Green-Marl/blob/master/apps/src/triangle_counting.gm]]

### Single-threaded
[[https://github.com/uwsampa/graphbench/blob/master/sequential/src/tc_main.cpp]]

### Giraph
[[https://github.com/uwsampa/graphbench/tree/master/Giraph/TriangleCounting]]

# Betweenness Centrality
### Single-threaded
[[https://github.com/uwsampa/graphbench/blob/master/sequential/src/bc.cpp]]

### Giraph
[[https://github.com/uwsampa/graphbench/tree/master/Giraph/BetweennessCentrality]]