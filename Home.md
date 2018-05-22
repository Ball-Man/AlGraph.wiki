# AlGraph
## What is it?
AlGraph is a graphical application which lets the user create their own direct graph and then execute the Bellman-Ford-Moore algorithm to find the shortest path between two given nodes. Its coded in java, using javafx, whcih was a prerequisite from our university.

## Features
Thanks to this program it's possible to:
* Create a random graph
* Add/remove nodes to/from the graph
* Add/remove edges to/from the graph
* Edit an edge's weight
* Save/load the current graph to/from file
* Execute the BFM algorithm step by step
* Execute the BFM algorithm all in one step

## Implementation
Here are explained the choices I made during the implementation process.

### Utilities
A couple of packages are pure utility and could probably be found in the java standard packages, but I decided to implement them anyway since this was for a data structure course.

#### Queue
The queue is a common data structure which follows the FIFO policy. I implemented a generic version of it, which required two classes:
* Queue<T>
* QueueElement<T>
The QueueElements are the actual linked list, while the Queue class is just an abstract layer which manages the whole thing.

#### Listable
Listable is an interface used to emulate a simple not homogeneous linked list. I used it to make an easy implementation of the graph's adjacency list.

#### Method
Method is an abstract class which requires a void() method called invoke to be implemented in its subclasses. This was the easiest way to emulate what a delegate is(from C#) or what a pointer to a function is(from C/C++). Apparently java has no delegates/pointers to functions, so I managed to emulate it with anonymous classes derived from Method.
This is also similar to what an EventHandler does in java.

#### Window
Window is another abstract class, which wants to represent a new window manager. In java new windows are created thanks to Stages, but it starts getting messy when you have plenty of new windows inside the same class. That's why I implemented the window class, which manages its own Stage.
Another aspect from the Window class: a Method is called when the class' close() method is invoked. This is used by the application to choose what happens when a specific window closes(similar to an event).

### AlGraph specific classes
Let's now briefly talk about the actual classes used by the AlGraph algorithm.

#### Core
The Core manages everything happening inside the application. It manages the menu, as well as the algorithm itself, obviously with the help of other classes.

#### Node
Represents a graph's node and manages its associated graphical elements. It's also listed to its edges thanks to Listable(adjacency list).

#### Edge
Represents a graph's edge and manages its associated graphical elements. It's also listed to other edges according to how the adjacency list is created(also thanks to Listable).

#### Graph
Manages an entire graph, using an adjacency list; A dynamic vector of Nodes, which are listed to their edges.
It can also be serialized.

#### BFM
Given a graph, it manages the Bellman-Ford-Moore algorithm's execution. It keeps track of the algorithm's status since it's able to execute it step by step thanks to the next() method.

#### BFMGUI
Given a Queue and a Vector it generates a GUI showing the inner elements. It's used to show graphically how the algorithm is working.

## The algorithm
The algorithm itself is described inside the application. Anyway, here's a quick pseudocode:
```cpp
// Assuming: V number of nodes in the graph
// Assuming: 'in' vector of false of V elements
// Assuming: 'd' vector of integers all set to +infinity
// Assuming: 'path' vector of integers
bfm(Graph graph, int root, bool in[], int d[], int path[])
Queue q = new Queue();
q.enqueue(root);
d[root] = 0;
while (not q.isEmpty())
  int u = q.dequeue();
  in[u] = false;
  for (v in graph.adj(u))
    if (d[u] + graph.weight(u, v) < d[v])
      path[v] = u;
      d[v] = d[u] + graph.weight(u, v);
      if (not in[v])
        q.enqueue(v);
        in[q] = true;
```
