## Analysis of plain recommendation systems

### Introduction

To start with we study the effect of existing recommendation policies on our fairness objective. We will refer to these existing policies as plain because they don't take into consideration the fairness objective.

1. How plain recommendation systems affect the fairness of a node and how the fairness of a network?
1. Do they enhance a prior tendency existing in the network? Are somehow biased? (e.g. towards the favored group or towards the biggest 
group).

We study the following plain recommendation systems: node2vec, resource allocation, Adamic Adar, Jaccard coefficient, preferential attachment and random. 

We point out that resource allocation, Adamic Adar, and Jaccard coefficient are more local recommenders, proposing nodes only in distance 2. This we expect to introduce bias in the evolution of the fairness in the network as we expect that social networks to be homophilic. We also point out that resource allocation, Adamic Adar, Jaccard coefficient, and preferential attachment assume the graph to be undirected.

We also expect from node2vec and preferential attachment to be biased (but a different kind) as they will intend to propose strong nodes.

For resource allocation, Adamic Adar, Jaccard coefficient, and preferential attachment we use NetworkX Python library.

### Run scripts

To compute the scores for all possible 
