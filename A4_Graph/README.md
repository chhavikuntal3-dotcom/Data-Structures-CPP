
A4 – Graph Algorithms
Aim

To implement graph representation and graph traversal algorithms using C++.

Programs Included
A4.1 – Graph Representation

Represent a graph using:

Adjacency Matrix
Adjacency List

Files:

GraphRepresentation.cpp
AdjacencyList.cpp
A4.2 – BFS and DFS

Implement Breadth First Search (BFS) and Depth First Search (DFS) using an adjacency list.

BFS uses a Queue.
DFS uses Recursion.
Display the order of visiting nodes.

Files:

BFS.cpp
DFS.cpp
A4.3 – Cycle Detection

Detect a cycle in an undirected graph using DFS.

Uses an adjacency list.
Uses a visited array.
Checks the parent vertex to detect a cycle.

File:

CycleDetection.cpp
A4.4 – Shortest Path Using BFS

Find the shortest path between two vertices in an unweighted graph using BFS.

Uses a Queue.
Stores parent vertices.
Displays the shortest path and distance.

File:

ShortestPathBFS.cpp
Requirements
C++ Compiler (GCC / G++)
Any C++ IDE or code editor
How to Compile and Run

Compile using:

bash
g++ filename.cpp -o output


Run on Windows:

bash
output.exe


Run on Linux:

bash
./output


Example:

bash
g++ BFS.cpp -o BFS
./BFS

Concepts Used
Graph Data Structure
Adjacency Matrix
Adjacency
