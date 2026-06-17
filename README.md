# 🌲 3D Maze Algorithm Visualizer

This project provides an interactive, real-time visualization of classic graph search algorithms—Breadth-First Search (BFS), Depth-First Search (DFS), A* Search, and Dijkstra's Algorithm—applied to randomly generated 3D mazes.

The goal is to visually compare how different pathfinding heuristics and strategies approach finding the shortest path between two points in a complex environment.

## 🗺️ Features

*   **Interactive 3D Environment:** Experience the maze in a full 3D space using Three.js.
*   **Algorithm Comparison:** Select and run multiple algorithms and observe differences like explored cells and path efficiency.
*   **Real-time Visualization:** Watch the pathfinding process unfold step-by-step (adjustable speed).
*   **Minimap View:** View an overhead, persistent minimap showing visited cells and the current path.
*   **Customization:**
    *   Adjust maze dimensions (Rows/Columns).
    *   Control visualization speed.
    *   Follow the walker in the 3D view.
*   **Aesthetic Enhancements:** The maze is decorated with procedural flora (trees, flowers, grass) for an immersive feel.

## 💡 Algorithms Featured

The visualizer implements and compares the following foundational search algorithms:

*   **Breadth-First Search (BFS):** Explores all neighbors at the current depth level before moving to the next depth level. Guarantees finding the shortest path in an unweighted graph.
*   **Depth-First Search (DFS):** Explores as far as possible along each branch before backtracking. Simple to implement but may find longer paths than necessary.
*   **A\* Search:** An informed search algorithm that uses a heuristic (estimated cost) to guide its search toward the goal, making it significantly faster than BFS/Dijkstra in most cases.
*   **Dijkstra's Algorithm:** Finds the shortest path from a single source node to all other nodes in a graph with non-negative edge weights.

## 🚀 Usage

Since this project is a web-based visualization, simply open the `index.html` file in any modern web browser.

### Interaction Guide

1.  **Generate Maze:** Use the **"🔄 New Maze"** button to generate a new, randomized maze layout.
2.  **Select Algorithm:** Use the dropdown menu to select the algorithm you wish to test (e.g., `A*`).
3.  **Set Parameters:** Adjust the **Rows** and **Cols** for maze size.
4.  **Speed Control:** Use the slider to control the visualization speed (slower = easier to follow).
5.  **Find Path:** Click **"🚀 Find Path"** to initiate the search. The path will be drawn, and explored cells will be marked with the algorithm's unique color.
6.  **Observe:** The 3D scene and minimap will update automatically to reflect the search progress.

