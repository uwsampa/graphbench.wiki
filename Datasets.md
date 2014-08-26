The Web Data Commons hyperlink graph
------------------------------------
[http://webdatacommons.org/hyperlinkgraph/](http://webdatacommons.org/hyperlinkgraph/)

The full dataset has 3.5 billion nodes and 128 billion (directed) edges, but they provide a number of smaller, summarized versions of the dataset. All are still fairly large, though.

The Twitter dataset everybody uses
----------------------------------
[http://an.kaist.ac.kr/traces/WWW2010.html](http://an.kaist.ac.kr/traces/WWW2010.html)

This was collected by Haewoon Kwak, Changhyun Lee, Hosung Park, and Sue Moon for their paper _What is Twitter, a Social Network or a News Media?_ published in WWW2010. The network has about 41M vertices and 1.4B edges.

Datasets from the Stanford Network Analysis Project
---------------------------------------------------
[http://snap.stanford.edu/data/index.html](http://snap.stanford.edu/data/index.html)

This includes a wide variety of datasets of all shapes and sizes. These are also part of the [University of Florida Sparse Matrix Collection](http://www.cise.ufl.edu/research/sparse/matrices/index.html) which has some very nice [visualizations of these networks](http://www.cise.ufl.edu/research/sparse/matrices/SNAP/).

Some highlights:
* [A small Web graph](http://snap.stanford.edu/data/web-Google.html) of 875K vertices and 5M edges.
* [A small Facebook dataset](http://snap.stanford.edu/data/egonets-Facebook.html) of 4K nodes and 88K (undirected) edges. Download the [combined dataset](http://snap.stanford.edu/data/facebook_combined.txt.gz) to get the whole thing in a standard edge list format.
* [A Friendster dataset of moderate size](http://snap.stanford.edu/data/com-Friendster.html). This is similar in size to the Twitter dataset mentioned previously: about 66M vertices and 1.8B edges.
* [Wikipedia adminship election data](http://snap.stanford.edu/data/wiki-Elec.html). This is a bipartite graph of about 7K vertices and 114K edges.

Synthetic data generators
---------
Kronecker generator: [[https://github.com/uwsampa/grappa/blob/master/applications/util/convert/convert.cpp]]
More coming soon....

File formats
-----
The current core format is tab-delimited ASCII edge lists. More info coming soon....

Other potential sources of datasets
-------------------------
We will continue to explore these and add more info on interesting ones.
* http://graphlab.org/downloads/datasets/
* http://select.cs.cmu.edu/code/graphlab/datasets.html
* http://snap.stanford.edu/data/
* http://www.infochimps.com/tags/graph
* crowdsourced geneaology data: http://erlichlab.wi.mit.edu/familinx/index.html
