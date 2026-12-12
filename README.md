# 🧩 Maze Generator and Path Finder
### A Java-Based Intelligent Maze Generation and Pathfinding System

![Java](https://img.shields.io/badge/Language-Java-orange?style=for-the-badge&logo=java)
![Algorithms](https://img.shields.io/badge/Algorithms-BFS%20%7C%20DFS-blue?style=for-the-badge)
![Project](https://img.shields.io/badge/Type-Data%20Structures%20%26%20Algorithms-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

## 📌 About the Project
**Maze Generator and Path Finder** is a Java-based application that generates random 2D mazes and finds paths between a designated starting point and destination using fundamental graph traversal algorithms.

The project demonstrates the practical implementation of **Breadth-First Search (BFS)** and **Depth-First Search (DFS)** to explore maze paths, understand algorithmic behavior, and compare their performance.

It provides a visual and interactive approach to understanding how different pathfinding algorithms navigate through obstacles and reach a destination.

## 🎯 Project Objectives

- Generate random 2D mazes.
- Define starting and destination positions.
- Implement BFS to find the shortest path.
- Implement DFS to explore possible paths.
- Validate movement and prevent movement through walls.
- Highlight the discovered path.
- Track path length and visited nodes.
- Compare BFS and DFS performance.
- Support saving and loading maze configurations.

## ✨ Key Features

### 1. Random Maze Generation
Creates a 2D maze with randomly generated obstacles, providing different maze configurations for testing.

### 2. BFS Pathfinding
Uses Breadth-First Search to explore the maze level by level and identify the shortest path in an unweighted maze.

### 3. DFS Pathfinding
Uses Depth-First Search to explore paths deeply before backtracking when necessary.

### 4. Path Visualization
Displays the discovered route by highlighting the path from the starting position to the destination.

### 5. Movement Validation
Ensures that movement follows valid maze boundaries and does not pass through blocked cells.

### 6. Performance Analysis
Displays useful information such as:
- Path length
- Number of visited nodes
- BFS vs DFS comparison

### 7. Save and Load Functionality
Allows maze configurations to be saved in a text file and loaded again for further exploration.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Java | Core programming language |
| 2D Arrays | Maze representation |
| Queue | BFS implementation |
| Stack / Recursion | DFS implementation |
| Graph Traversal | Pathfinding logic |
| File Handling | Saving and loading mazes |
| Object-Oriented Programming | Code organization and implementation |

## 🧠 Algorithms Implemented

### Breadth-First Search (BFS)

BFS explores neighboring cells level by level using a queue.

**Why BFS?**
- Guarantees the shortest path in an unweighted maze.
- Explores nodes systematically.
- Useful for shortest-path problems.

### Depth-First Search (DFS)

DFS explores one possible direction as deeply as possible before backtracking.

**Why DFS?**
- Demonstrates depth-based exploration.
- Uses a stack or recursion.
- Helps understand backtracking and graph traversal.

### BFS vs DFS Comparison

| Parameter | BFS | DFS |
|---|---|---|
| Data Structure | Queue | Stack / Recursion |
| Approach | Level by level | Depth first |
| Shortest Path | Guaranteed in unweighted graphs | Not guaranteed |
| Memory | Can require more memory | Often lower, but depends on graph |
| Exploration | Systematic | Goes deep before backtracking |

## 📂 Project Structure

```text
Maze-Generator-and-Path-Finder/
│
├── src/
│   └── Java source files
│
├── README.md
│
└── Saved Maze Files/
    └── Saved maze configurations
```

*Note: Update this structure according to the actual folders and filenames in your project.*

## ⚙️ How to Run the Project

### Prerequisites
- Java Development Kit (JDK) installed.
- Any Java-supported IDE (VS Code, IntelliJ IDEA, or Eclipse).

### Steps

1. Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/Maze-Generator-and-Path-Finder.git
```

2. Open the downloaded project folder in your IDE.

3. Locate the main Java class containing the `main()` method.

4. Compile the Java files if required.

5. Run the main class.

**Note:** Replace the repository URL with your actual GitHub repository link. The exact run command depends on your main class and project structure.

## 📊 Learning Outcomes

Through this project, we gained practical experience in:

- Implementing BFS and DFS algorithms.
- Understanding queues, stacks, and 2D arrays.
- Applying graph traversal concepts to real-world problems.
- Using object-oriented programming principles.
- Working with Java file handling.
- Comparing algorithmic approaches.
- Improving logical thinking and problem-solving skills.

## 🚀 Future Enhancements

Some potential improvements for future versions include:

- Interactive GUI using Java Swing or JavaFX.
- Adjustable maze dimensions.
- More maze-generation algorithms.
- Additional pathfinding algorithms such as Dijkstra's and A*.
- Real-time animation of BFS and DFS exploration.
- Detailed algorithm performance statistics.

## 👩‍💻 Project Information

**Project Name:** Maze Generator and Path Finder

**Domain:** Java Development | Data Structures and Algorithms

**Language:** Java

**Core Concepts:** BFS, DFS, Graph Traversal, 2D Arrays, Queue, Stack, File Handling and OOP.

## ⭐ Why This Project?

This project bridges the gap between theoretical data structures and practical implementation. It demonstrates how fundamental graph algorithms can solve real-world navigation and pathfinding problems.

It also provides a practical understanding of algorithm efficiency, data structures, and problem-solving techniques using Java.

---

### Thank You for Visiting! 💙

If you find this project interesting, consider giving it a ⭐ on GitHub!

**Built with Java | Focused on Logic, Algorithms & Problem Solving.**
