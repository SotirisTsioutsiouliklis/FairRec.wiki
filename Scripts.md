This page provides information about the scripts and how to use them.

* **`getSourceNodes.py`**: Selects a proportion of the nodes in the network with the specified policy and writes them in a file.

  General case: `python3 getSourceNodes.py -p <policy> -a <additional_arguments> -o <output_file>`<br/>
  If <output_file> is not specified, default name is used.

  Implemented policies:

    * **Random**:

       General use: `python3 getSourceNodes.py -p random -a <percentage_of_nodes> -o <output_file>`.

       Example: `python3 getSourceNodes.py -p random -a 10 -o random_source_nodes.csv`

       Default <output_file> = `f"random_source_nodes_{percentage}.csv"`

* **`getCandidateEdges.py`**:
