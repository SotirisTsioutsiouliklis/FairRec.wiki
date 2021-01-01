# Pipeline for experiments

This page describes the pipeline for our experiments, it also describes the way to use the scripts in the repository. The last means, their parameters, possible conventions, and the outputs of each script.

`getSourceNodes.py`: Selects a proportion of the nodes in the network with the specified policy and writes them in a file.

  General case: `python3 getSourceNodes.py -p <how_to_select> -a <additional_arguments> -of <output_file>`<br/>
  If <output_file> is not specified, default name is used.

Implemented policies:

  1. Random:

     General use: `python3 getSourceNodes.py -p random -a <percentage_of_nodes> -of <output_file>`.<br/> e.g. `python3 getSourceNodes.py -p random -a 10 -of random_source_nodes.csv`<br\>
     Default <output_file> = f"random_source_nodes_{percentage}.csv"

     


