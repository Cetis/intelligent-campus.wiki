## Table of Contents
*	1.0	[Algorithm Matrix](./Measures-Catalogue#matrix)
*	2.0	[List of Algorithms ](./Measures-Catalogue#list)



<a name="matrix"></a>
## 1.0 Matrix of Measures and Usecases


<a name="list"></a>
## 2.0 List of Algorithms

## 2.1 Wayfinding

## 2.1.1 A*
<table>
<tr><th align="left">Algorithm</th><td>A*</td></tr>
<tr><th align="left">Description</th><td>The most common algorithm for quickly finding one of the best routes from a source to a destination</td></tr>
<tr><th align="left">Measures</th><td>Given a current location and a target location, A* can deliver a path as a series of target nodes. A modified A* algorithm can add additional journey requirements if these are incorporated into the model, e.g. traffic/occupancy, accessibility etc.<td></tr>
<tr><th align="left">Models</th><td>A* requires that the space to be traversed is represented as an array of linked lists, so that each node (location) has a list of reachable nodes, with each vertex containing information such as travel time accessibility, congestion etc. A* can also use a square grid system, where each node is a square taken from a map and marked as passable/impassable, for example from scanning a real-world map.<td></tr>
<tr><th align="left">Examples</th><td></tr>            
</table>

## 2.1.2 BFS
<table>
<tr><th align="left">Algorithm</th><td>BFS - Breadth First Search</td></tr>
<tr><th align="left">Description</th><td>A common algorithm for quickly finding a route from a source to a destination. BFS is fast and always returns the path with the smallest number of steps, but is primarily useful for unweighted graphs.</td></tr>
<tr><th align="left">Measures</th><td>Given a current location and a target location, BFS can deliver a path as a series of target nodes.<td></tr>
<tr><th align="left">Models</th><td>BFS requires that the space to be traversed is represented as an array of arrays, so that each node (location) has a list of reachable nodes. This means it can be used with very simple data models consisting of locations with a list of adjacent locations.<td></tr>
<tr><th align="left">Examples</th><td></td></tr>
</table>

## 2.1.3 Dijkstra's algorithm

<table>
<tr><th align="left">Algorithm</th><td>Dijkstra's algorithm </td></tr>
<tr><th align="left">Description</th><td>One of the first wayfinding algorithms. For a given source node in the graph, the algorithm finds the shortest path between that node and every other. It can also be used for finding the shortest paths from a single node to a single destination node by stopping the algorithm once the shortest path to the destination node has been determined.</td></tr>
<tr><th align="left">Measures</th><td> </td></tr>
<tr><th align="left">Models</th><td>The algorithm requires that the space is represented as a set of nodes and vertices with travel time (or some other factor) on each vertex.<td></tr>
<tr><th align="left">Examples</th><td>  </td></tr>  
</table>

## 2.1.4 ACO

<table>
<tr><th align="left">Algorithm</th><td> </td></tr>
<tr><th align="left">Description</th><td> </td></tr>
<tr><th align="left">Measures</th><td> </td></tr>
<tr><th align="left">Examples</th><td>  </td></tr>  
</table>
## 2.1.4 ACO

<table>
<tr><th align="left">Algorithm</th><td> </td></tr>
<tr><th align="left">Description</th><td> </td></tr>
<tr><th align="left">Measures</th><td> </td></tr>
<tr><th align="left">Examples</th><td>  </td></tr>  
</table>


## 2.1.5 A* with Knowledge Levels

Combines a heuristic pathfinding algorithm such as A* with multiple levels of knowledge within the representation. For example, first running A* to find the shortest route between buildings, then again to find the shortest route within the target building.
 