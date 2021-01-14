## bfs - breadth first search
### mainly for strongly connected componet

![bfs](https://raw.githubusercontent.com/sivanyahav/OOP-Ex3/main/data/dfs.gif)

bfs algorithm is actually to go from one node to all other node to check if the graph is connected,  that initializes all nodes in false And then he goes over the nodes again and he starts at a certain node and goes over all his neighbors and every node he visited makes it true, and that way we know if there is a node that is not connected to the other nodes because it will remain marked in false. This algorithm is used in the Isconnected function to check whether the graph is linked - whether it is possible to reach any other vertex in the graph from any vertex

******************************************

## dijkstra 
### mainly to find shortest path from almony to plony

![dijk](https://www.geeksforgeeks.org/wp-content/uploads/Fig-11.jpg)

in the paint we see that shortest path from 2 to 7 is **2->5->6->7 instead of 2->1->7**

dijkstra work by getting 2 nodes - source node and -destination node, the algorithm should get from the src node to the dest node and go through the nodes with the lowest weight. The algorithm works as follows: We will first initialize all the weights of the nodes to infinity so that we know which node we have not yet updated, and then we set a priority queue that will contain the nodes we will visit and update their weights. we enter the first node and initialize its weight to 0, and all the other nodes in the graph are initialized to infinity. For the current junction, we will include all its neighbors and update their temporary weights. The weight of each node is updated according to the parent weight of that node plus the distance between them which is the weight on the edge. Then the same node we started with becomes the father of this node and leaves the queue, it is marked as one we have already visited and we will not return to it again. when the algorithm is finished we get the shortest path betweeen these nodes. we get it as shortest_path which give us the actual number it will take to travel from sec to dest, give us the path from src to dest by nodes we have to go.

