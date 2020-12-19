# Overview
- We implement the interfaces above and the fucntions

- we get functionality of loading saving, creating graphs

- we also have Algorithems like check if the graph is fully connected and find the fastest path between any two points.

### Algorithms
- The methods: `isConnected`, `shortestPath` and `shortestPathDist` are based on two well known algorithms:

  - **BFS - Breadth-first search:** This algorithm is used by `isConnected` method for traversing the graph, we use it twice once to see if Node is connected
  to all, and then too see if everything connected to node we do it by "reversing" the graph edges.
  - **Dijkstra:** This algorithm is used by `shortestPath` and `shortestPathDist` methods to find the shortest path between two vertices.

### Location
  ![Image of graph ds methods](https://github.com/miko-t/OOEx2/blob/main/res/locationPart1.png?raw=true)