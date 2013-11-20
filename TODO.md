## Graph Kernels
* Triangle counting
* Shortest path
* Bipartiteness testing

## Functionality
* Result validation
* Kronecker graph generator
* Support separate timing for pre-processing and actual analysis

## Convert real datasets
* [Twitter](http://bickson.blogspot.com/2012/03/interesting-twitter-dataset.html)
* [Wikipedia elections](http://snap.stanford.edu/data/wiki-Elec.html)
* [Web](http://webdatacommons.org/hyperlinkgraph/)
* Look at the other ones from Stanford SNAP

## Things to look at/think about
* What applications will we support? Candidates are OpenMaps routing, the LDBC benchmarks Luis emailed around. 
* How do we support incremental processing? For example, maybe a benchmarks could be: do X, add some more data, do X again. Whoever can do incremental processing better will do well. 
