Flight Management System

A C++ Flight Management System developed as a Data Structures and Algorithms (DSA) project.

Project Overview

This project manages flight records, runway priorities, and airport routes using three major data structures: Binary Search Tree, Max Heap, and Graph.

Data Structures Used

1. Binary Search Tree (BST)

Used to manage flight records based on Flight ID.

- Add and search flights.
- Cancel flights.
- Display flights in sorted order.
- Search flights within an ID range.
- Count flights by destination.

2. Max Heap (Priority Queue)

Used to manage the runway departure queue.

- Emergency flights receive the highest priority.
- Delayed flights receive the next priority.
- Scheduled flights receive the lowest priority.
- Delay time is also considered when calculating priority.
- Earlier departure time and lower Flight ID are used to break ties.

3. Graph

Used to represent airports and their routes through an adjacency list.

- Display the airport network.
- Find reachable airports using BFS.
- Find routes with the fewest stops using BFS.
- Find possible routes using DFS.
- Find the route with the shortest total distance.

File Handling

The project uses two text files:

- "flights.txt" — stores flight records.
- "routes.txt" — stores airport routes and distances.

Technologies

- C++
- Data Structures and Algorithms
- File Handling
- Dev-C++ 5.11

How to Run

1. Open the project in a C++ IDE such as Dev-C++.
2. Compile and run "main.cpp".
3. Keep "flights.txt" and "routes.txt" in the working directory so the program can access them.

Project Purpose

This project demonstrates the practical implementation of fundamental data structures and algorithms in a Flight Management System.
