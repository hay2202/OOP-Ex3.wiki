# (class)GraphAlgo(GraphAlgoInterface):

**`------------->**Terminology of class`**

- from typing import List  
- import GraphInterface   
- import queue  
- import json  
- import random   
- import matplotlib.pyplot as plt  
- from src.GraphAlgoInterface import GraphAlgoInterface  
- from src.DiGraph import DiGraph  
- from src.node import Node  

**`#-----------> **Dijkstra Algorithm**<---------------------#`**

(From Wikipedia)
Dijkstra's algorithm (or Dijkstra's Shortest Path First algorithm, SPF algorithm) 
is an algorithm for finding the shortest paths between nodes in a graph,
For a given source node in the graph, the algorithm finds the shortest path between that node and every other.
It can also be used for finding the shortest paths from a single node to a single destination node by stopping the algorithm
 once the shortest path to the destination node has been determined. For example, if the nodes of the graph represent cities and edge path costs 
represent driving distances between pairs of cities connected by a direct road (for simplicity, ignore red lights, stop signs, toll roads and other obstructions),
 Dijkstra's algorithm can be used to find the shortest route between one city and all other cities. 


**`#------------->**DFS Algorithm**<-------------------------# `**

Depth-first search (DFS) is an algorithm for traversing or searching tree or graph data structures. The algorithm starts at the root node (selecting some arbitrary node as the root node in the case of a graph) and explores as far as possible along each branch before backtracking.s



***

**`#-------------->**Realizations**<-----------------------#`** 

###   def __init__(self, g: GraphInterface = None):  
         A constructor that creates a new graph without values
   
---------------  
### def dijkstra(g, src, dest):  
       Function description
Dijkstra's algorithm useful to find the shortest path between two given nodes,
 * in a weighted directed graph. It picks the unvisited vertex with the lowest distance,
 * calculates the distance through it to each unvisited neighbor, and updates
 * the neighbor's distance if smaller. Mark visited when done with neighbors.
 * 'w' - is for calculate the distance to this vertex.
 * 'info' - is for mark if the vertex visited.
 * 'path' - {} for each vertex to save his parent and rebuild into a list.
 * Time complexity: O(E+VLOGV)

---------------  
### def dfs(key: int, g: GraphInterface, k):  

 Function description    
         * Get a list, graph, and key  
         * Put the vertex in the stack and put the vertex in the list and mark the vertex we got  
         * Find the first organ from the stack  
         * Put the whole edge into a list  
         * Going through the whole edge and asking if we did not go over the vertex that is on the side  
         * If we did not go through it then put it into our data structures and continue like this to go through the whole graph      

---------------  
### def reset(g):  
    
 Resets the weight, tag and info users after performing dfs or and transpose.   

---------------    
### def transpose(g: GraphInterface):    
   
  Invert all the sides of the graph, turn the direction of the sides. 

---------------  
***

**`-------------------**Realizations of Interfaces**--------------------`** 
  
### def get_graph(self) -> GraphInterface:  
         
        return: the directed graph on which the algorithm works on.

---------------  
### def load_from_json(self, file_name: str) -> bool:  

        Loads a graph from a json file.
        @param file_name: The path to the json file
        @returns True if the loading was successful, False o.w.

---------------  
### def save_to_json(self, file_name: str) -> bool:  

        Saves the graph in JSON format to a file
        @param file_name: The path to the out file
        @return: True if the save was successful, False o.w.
---------------  
### def shortest_path(self, id1: int, id2: int) -> (float, list):  

        Returns the shortest path from node id1 to node id2 using Dijkstra's Algorithm
        @param id1: The start node id
        @param id2: The end node id
        @return: The distance of the path, the path as a list

---------------    
### def connected_component(self, id1: int) -> list:  

        Finds the Strongly Connected Component(SCC) that node id1 is a part of.
        @param id1: The node id
        @return: The list of nodes in the SCC

---------------  
### def connected_components(self) -> List[list]:  

        Finds all the Strongly Connected Component(SCC) in the graph.
        @return: The list all SCC

---------------  
### def plot_graph(self) -> None:  

        Plots the graph.
        If the nodes have a position, the nodes will be placed there.
        Otherwise, they will be placed in a random but elegant manner.
        @return: None

---------------   

### - [For to implementaion GraphAlgo](https://github.com/hay2202/OOP-Ex3/blob/master/src/GraphAlgo.py)
