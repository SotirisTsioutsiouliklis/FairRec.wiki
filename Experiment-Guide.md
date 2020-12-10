## Analysis of plain recommendation systems.

1. How plain recommendation systems affect the fairness of a node and how the fairness of a network?
1. Do they enhance a prior tendency existing in the network? Are somehow biased? (e.g. towards the favoured group or towards the biggest 
group).

We study the following plain recommendation systems: node2vec, resource allocation, Adamic Adar, Jaccard coefficient, preferential attachment and random. 

We point out that resource allocation, Adamic Adar and Jaccard coefficient are more local recommenders, proposing nodes only in distance 2. This we expect to introduce bias in the evolution of the fairness in the network as we expect that social networks to be homophilic.

We also expect from node2vec and preferential attachment to be biased (but different kind) as they will intend to propose strong nodes.

## 