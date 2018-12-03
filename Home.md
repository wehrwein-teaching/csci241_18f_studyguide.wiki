# CSCI 241 Midterm Study Guide

### Objectives From Each Lecture

###### L01
* Be able to count the best-case and worst-case number of primitive operations in a method that uses loops, if statements, and return statements.
* Understand the distinction between interface and implementation, and the corresponding distinction between abstract data types and their implementations.

###### L02
* Understand the motivation behind asymptotic runtime analysis.
* Be able to take an operation count, in terms of input size n, and determine the big-O runtime class it belongs to.

###### L03
* Be able to analyze an algorithm’s correctness using a given loop invariant.
* Be able to describe in words, implement using a loop invariant, and analyze the runtime of insertion and selection sort.
* Know the definition and uses of preconditions and postconditions.

###### L04
* Understand how recursive methods are *executed*.
* Be able to understand and develop recursive methods *without* thinking about how they are executed.

###### L05
* Know the generic steps of a divide-and- conquer algorithm.
* Thoroughly understand the mechanism of mergesort and quicksort.
* Be prepared to implement merge and partition helper methods.

###### L06
* Thoroughly understand the mechanism of mergesort and quicksort.
* Be prepared to implement merge and partition helper methods.
* Know how to determine whether a sort is in-place and stable.

###### L07
* Understand the distinction between comparison and non-comparison sorts.
* Know the runtime and other tradeoffs between O(n log n) comparison sorts and radix sort.
* Be prepared to implement radix sort.

###### L08
* Understand the definition of a tree.
* Know the basic terminolog associated with trees:
    * Root, child, parent, leaf, height, depth, subtree, descendant, ancestor.
* Be able to write a tree class and simple recursive processing methods.
    * descendent, ancestor

###### L09
* Know the definition and uses of a binary search tree.
* Be prepared to implement, and know the runtime of, the following BST operations:
    * searching
    * inserting
    * deleting

###### L10
* Know what a balanced BST is and why we want it.
* Be able to implement rotations in BSTs

###### L11
* Know the definition of balance factor.
* Know the definition of an AVL tree.

###### L12
* Be able to implement AVL rebalancing.

###### L13
* Understand how public and private members in Java reflect the separation between interface and implementation.
* Understand the purpose and interface of the Set ADT, and how AVL trees implement it.

###### L14
* Understand the purpose and interface of the Priority Queue ADT.
* Know the how the add, peek, and poll operations of a Priority Queue behave.
* Know the definition and properties of a heap.

###### L15
* Understand how to implement a Priority Queue using a heap
* Understand the storage mechanism for heaps.
* Be prepared to implement a heap's add, peek, and poll operations.

###### L16
* Understand inheritance in Java.
* Know how to use and implement generic classes.
* Know how to catch and throw exceptions.

###### L17
* Know the purpose, definition, and properties hash functions.
* Know how to use a hash function to implement a hash table.
* Know how to use modular arithmetic to construct a basic hash function on integers.
* Know how to implement a HashSet using chaining for collision resolution.

###### L18
* Understand the purpose and operations of the Map ADT.
* Know how to respond to large hash table load factors by resizing the array and rehashing.
* Know how to avoid using LinkedList buckets using open addressing with linear or quadratic probing.
* Understand the relationship between Java Object’s hashCode and equals methods.

###### L19
* Know the definition of a graph
* Know the following graph terminology:
  * node/vertex
  * edge/arc
  * directed/undirected
  * adjacent
  * (in/out-)degree
  * path 
  * cycle

###### L20
* Additional graph terminology:
  * Tree (graph definition)
  * Subgraph
  * Planarity
* Understand how to represent a graph using:
  * adjacency list
  * adjacency matrix
* Be able to implement and analyze the runtime of simple graph operations on adjacency matrices and adjacency lists.
* Know how to detect whether a directed graph is acyclic using Topological Sort

###### L21
* Understand and be able to implement graph traversal/search algorithms:
  * Depth-first search
  * Breadth-first search

###### L22
* Know what a weighted graph is.
* Understand the intuition behind Dijkstra’s shortest paths algorithm.
* Be able to execute Dijkstra’s algorithm manually on a graph.

###### L23
* Know how to implement Dijkstra efficiently (as in A4).
* Know how to augment Dijkstra to keep backpointers in order to reconstruct the sequence of nodes in a shortest path.
* Understand a proof that Dijkstra’s algorithm is correct.

###### L24
* Understand the definition of spanning tree
* Understand the additive and subtractive
approaches to finding spanning trees.
* Understand the definition of a minimum spanning tree.

###### L25
* Understand the concept of a greedy algorithm, and recognize that only some problems can be solved optimally using a greedy strategy.
* Be able to run Kruskal’s algorithm and Prim’s algorithm on a graph on paper.
* Understand how to implement Prim’s algorithm using a priority queue of edges.


### ABCD Questions, Practice Problems, etc.
This list is incomplete. If you encounter a practice problem that is not listed, contributions are
welcome and will likely be appreciated by your fellow classmates. To contribute, click the Edit
button at the top of this wiki page and add to the list below. Please include the lecture and slide
number, type of problem, and a few words describing the topic.

List of known practice problems and ABCD questions:
* L02 slide 17 - ABCD question on Big-O runtime analysis.
* L03 slide 22 - practice problems on loop invariants and selection/insertion sort.
* L14 slide 11 - practice problems on implementing the Set ADT.
* L14 slide 16 - ABCD question on the definition of a heap.
