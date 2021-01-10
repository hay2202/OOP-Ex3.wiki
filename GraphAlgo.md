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

  1.     public DWGraph_Algo() 
        // A constructor that creates a new graph without values
   
---------------  
 2.   
        public DWGraph_Algo(directed_weighted_graph g)
        // init to graph


***

**`-------------------**Realizations of Interfaces**--------------------`** 

1.        @Override
        public void init(directed_weighted_graph g)
        
        //Init the graph on which this set of algorithms operates on.

---------------

2.      @Override
        public directed_weighted_graph getGraph()
        
        //Return the underlying graph of which this class works.
---------------
 3.       @Override
            public directed_weighted_graph copy()
            
            // Compute a deep copy of this graph.
            * the node_id stay the same as the original.
            * The method getting a set of all the nodes in the graph,
            * with all their neighbours and copying them to a new node in a new graph.
            *
            * @return deep copy of the graph.
---------------

4.         @Override
        public boolean isConnected() 

        //Returns true if and only if (iff) there is a valid path from each node to each
        * other node.
---------------
5.        @Override
        public double shortestPathDist(int src, int dest)
        
        // The method go through the vertices from the start node to the destination node
        * by using Dijkstra's Algorithm.
        * returns the length of the shortest path between src to dest
        * this method is for weighted graph.
        * if no such path --> returns -1
        *
        * @param src  - start node
        * @param dest - end (target) node

---------------
6.       @Override
        public List<node_data> shortestPath(int src, int dest) 
        
       //The method go through the vertices from the start node to the destination node
        * by using Dijkstra's Algorithm.
        * returns the shortest path between src to dest - as an ordered List of nodes:
        * src--> n1-->n2-->...dest
        * if no such path --> returns null;
        * this method is for weighted graph.
        *
        * @param src  - start node
        * @param dest - end (target) node

---------------
7.        @Override
        public boolean save(String file)

        //Saves this weighted (directed) graph to the given
        * file name - in JSON format
        *
        * @param file - the file name (may include a relative path).
        * @return true - iff the file was successfully saved

---------------
8.       @Override
        public boolean load(String file)
        
        // This method load a graph to this graph algorithm.
        * if the file was successfully loaded - the underlying graph
        * of this class will be changed (to the loaded one), in case the
        * graph was not loaded the original graph should remain "as is".
        *
        * @param file - file name of JSON file
        * @return true - iff the graph was successfully loaded.



---------------
9.
        private void dfs(int key, directed_weighted_graph g)
             

             Function description
             * Goes through all the vertices and sides of the graph.
             * First check if we have passed the vertex in each operation of the recursion.
             * Then marks the vertex we went through.
             * He then goes through a loop on all of his neighbors.
             * Performs on any vertex that houses the recursion.
             * This action in recursion we always go back to the next neighbor
             * and from there continue until finally he returns to the starting point.
             * The time complexity of the algorithm is O(E+V) ,Because it goes through
             * all the vertices and edges of the graph.
             * <p>
             * "p"- This is a marking we have passed.
             *
             * @param key-vertex start.
---------------
10.
        private void dijkstra(int start, int end) 

        Function description
        Dijkstra's algorithm useful to find the shortest path between two given nodes,
         * in a weighted directed graph. It picks the unvisited vertex with the lowest distance,
         * calculates the distance through it to each unvisited neighbor, and updates
         * the neighbor's distance if smaller. Mark visited when done with neighbors.
         * 'weight' - is for calculate the distance to this vertex.
         * 'info' - is for mark if the vertex visited.
         * 'path' - HashMap for each vertex to save his parent and rebuild into a list.
         * Time complexity: O(E+VLOGV)

---------------
11.
        private void resetTI(directed_weighted_graph g)
        
        // * reset 'tag','info' and 'weight' fields of each node in a given graph.
           * to reuse them for next time.

---------------
12.
        private directed_weighted_graph transpose(directed_weighted_graph g)
        
        // transpose the given graph by deep copy and flip the edges.
        * use for isConnected algorithms
        *
        * @param g
        * @return transGraph
      
------------------------------
