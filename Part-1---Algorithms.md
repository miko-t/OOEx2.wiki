### Algorithms
- The methods: `isConnected`, `shortestPath` and `shortestPathDist` are based on two well known algorithms:

  - **BFS - Breadth-first search:** This algorithm is used by `isConnected` method for traversing the graph, we use it twice once to see if Node is connected to all, and then too see if everything connected to node we do it by "reversing" the graph edges.
  - **Dijkstra:** This algorithm is used by `shortestPath` and `shortestPathDist` methods to find the shortest path between two vertices.

### Class Overview
![Image of graph ds constructors](https://github.com/miko-t/OOEx2/blob/main/res/Part1_IMP.png?raw=true)

## Heap
- We are using a heap implementation to increase the search speed, for the path we can "save" the index of any node as tag, thus we can get O(1) search function on our heap, 
and O(log n) update key.

### Heap Overview
![Image of graph ds methods](https://github.com/miko-t/OOEx2/blob/main/res/Heap.png?raw=true)

## Json objects
- We use Jsons as load save and copy, methods

### Json classes
![Image of graph ds methods](https://github.com/miko-t/OOEx2/blob/main/res/Part1_Utilities.png?raw=true)