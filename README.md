# Autonomous-Delivery-agent-that-navigates-a-2D-grid-city-to-deliver-packages
This repository features an Autonomous Delivery Agent that navigates a 2D grid to deliver packages. It’s a practical demonstration of pathfinding algorithms, robotics simulation, and grid-based navigation. The agent's core function is to find the most efficient path from its starting point to various destinations while avoiding obstacles. 
This project showcases how classic computer science algorithms can solve real-world problems in a simulated environment.

Key Features
Grid-Based Environment: The simulation uses a 2D grid where each cell represents a location. Obstacles are defined within this grid to test the agent’s navigation skills in complex terrains. The environment is fully customizable, allowing you to create different layouts.

Pathfinding Algorithms: The agent uses an optimized pathfinding algorithm, such as A* Search (A-star), to find the shortest and most efficient path. The A* algorithm intelligently guides the search, making it far more efficient than simpler methods like Breadth-First or Depth-First Search.

Real-time Visualization: A visualization component displays the agent's movement, the calculated path, and the obstacles in real-time. This provides a clear, intuitive way to see the algorithm in action and understand the agent's decisions.

Package Delivery Simulation: The project can handle multiple delivery tasks. The agent calculates the optimal route to deliver all packages in the most efficient order, demonstrating practical route optimization.

Technologies Used
Python: The core logic is built using Python.

Pygame: Used for the graphical user interface (GUI) and visualization.

How to Run
Clone the repository: git clone https://github.com/your-username/your-repo-name.git

Navigate to the project directory: cd your-repo-name

Install dependencies: pip install -r requirements.txt

Run the simulation: python main.py
