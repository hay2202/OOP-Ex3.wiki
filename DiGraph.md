# (class)DiGraph(GraphInterface)

------------>**Terminology of class**
- from src.GraphInterface import GraphInterface  
- from src.node import Node  

- mc - Responsible for the number of actions performed on the changes in the graph
- int num_of_edges - Count the edge in the graph

- int num_of_nodes - Count the node in the graph

- Nodes = {} - Contains all vertices in the graph, key=id , value=Node

- Edges = {}- Contains all edge in the graph , key=id , value={} -> (key=id,value=weight)
 
- in_edges = {} - all the nodes connected to (into) node_id .

#--------------------------->**Realizations**<--------------------------------# 
    
    
### def __init__(self):
        constructor of class, Initialize the parameters.
---------------  
###  def has_edge(self, id1, id2):  
        Checks whether there is an edge between the two vertices
        @param id1: The start vertex
        @param id2: The end vertex
        @return : True if there is an edge, otherwise false. 

---------------
### def __str__(self):  
      Prints the graph

{-------------------**Realizations of Interfaces**--------------------} 

1. ### def __eq__(self, other):  
          Compares two graphs to see if they are identical.    
---------------
2. ### def v_size(self) -> int:  
          Returns the number of vertices in this graph. 
---------------
3. ### def e_size(self) -> int:  
         Returns the number of edges in this graph. 
---------------
4. ### def get_mc(self) -> int:  
         Returns the current version of this graph,
         on every change in the graph state - the MC should be increased. 
---------------
5. ### def get_all_v(self) -> dict:  
        """ return a dictionary of all the nodes in the Graph,
         each node is represented using a pair  (key, node_data) """
---------------
6. ### def all_in_edges_of_node(self, id1: int) -> dict:  
        return a dictionary of all the nodes connected to (into) node_id ,
        each node is represented using a pair (key, weight). 
---------------
7. ### def all_out_edges_of_node(self, id1: int) -> dict:
        return a dictionary of all the nodes connected from node_id , each node is represented using a pair (key,
        weight). 
---------------
8. ### def add_edge(self, id1: int, id2: int, weight: float) -> bool:  
        Adds an edge to the graph.
        @param id1: The start node of the edge
        @param id2: The end node of the edge
        @param weight: The weight of the edge
        @return: True if the edge was added successfully, False o.w.

        Note: If the edge already exists or one of the nodes dose not exists the functions will do nothing. 
---------------
9. ### def add_node(self, node_id: int, pos: tuple = None) -> bool:  
        Adds a node to the graph.
        @param node_id: The node ID
        @param pos: The position of the node
        @return: True if the node was added successfully, False o.w.

        Note: if the node id already exists the node will not be added. 

---------------
10. ### def remove_node(self, node_id: int) -> bool:  

        Removes a node from the graph.
        @param node_id: The node ID
        @return: True if the node was removed successfully, False o.w.

        Note: if the node id does not exists the function will do nothing. 
---------------
11. ### def remove_edge(self, node_id1: int, node_id2: int) -> bool:  
        Removes an edge from the graph.
        @param node_id1: The start node of the edge
        @param node_id2: The end node of the edge
        @return: True if the edge was removed successfully, False o.w.

        Note: If such an edge does not exists the function will do nothing. 

---------------

### - [For to implementaion DiGraph](https://github.com/hay2202/OOP-Ex3/blob/master/src/DiGraph.py)
