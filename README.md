# Maze Solver - Ant Colony Optimization (ACO)
> University project focused on implementing swarm intelligence algorithms to solve dynamically generated mazes.

## About The Project
This application was developed as a two-person university project to demonstrate the practical application of the Ant Colony Optimization (ACO) algorithm. The software simulates the behavior of an ant swarm navigating through a complex, dynamically generated maze to find the most optimal path from the starting point to the exit. 

The application is built using C# and Windows Forms, featuring a highly customizable simulation environment where users can tweak the core mathematical parameters of the ACO algorithm in real-time.

<p align="center">
 <img width="1373" height="810" alt="image" src="https://github.com/user-attachments/assets/bcebb34c-f711-4479-b01d-24d55a638e91" />

</p>

---

## Key Features & Simulation Parameters

The software provides a comprehensive control panel that allows users to adjust both the environment and the behavior of the swarm:

* **Dynamic Maze Generation:** Users can define the exact width and height of the grid. The system automatically carves a random, solvable maze using a depth-first search (DFS) approach before the simulation starts.
* **Customizable Swarm Variables:**
  * **Ant Count:** The number of active agents in the maze.
  * **Pheromone Deposit Rate:** The strength of the pheromone trail left by an ant upon making a move.
  * **Evaporation Rate:** The speed at which existing pheromone trails disappear over time, preventing the swarm from permanently committing to sub-optimal paths.
  * **Colony Lifespan:** The maximum number of steps an ant can take before expiring.
* **Operation Modes:** * **Automatic Mode:** Runs the simulation continuously using a dedicated background thread, allowing users to watch the swarm solve the maze in real-time.
  * **Manual Mode:** Allows the user to advance the simulation step-by-step to closely observe the decision-making process of individual agents.

---

## Advanced Logic: Death Loop Prevention
A common issue in basic ACO implementations is the "Death Spiral" or "Death Loop" — a scenario where ants get trapped in a dead-end loop because the local pheromone concentration becomes too strong to ignore, causing the ants to walk in circles until the simulation halts.

To solve this, a **Fast Reset System** was implemented based on the *Colony Lifespan* parameter. 
Every ant has a predefined "life" counter (number of iterations). If an ant gets stuck in a loop and fails to find the exit before its life reaches zero, the system considers it trapped. The ant is immediately killed and respawned at the starting point. Meanwhile, the strong pheromones in the dead-end are left to evaporate naturally without being reinforced, eventually allowing subsequent ants to avoid the trap.

---

## Dual Visualization System
To provide a deep understanding of the algorithm's mechanics, the UI features two synchronized, real-time visualization panels:

1. **Ant View (Top Panel):** Displays the physical location of the swarm within the maze. The color of the path changes based on the density of ants currently occupying a specific node (from light yellow to dark red).
2. **Pheromone View (Bottom Panel):** A heat map representation of the pheromone trails left by the swarm. Nodes with higher pheromone concentrations are drawn in darker shades of purple/magenta, indicating the paths highly favored by the algorithm.

---

## Architecture & Technologies
* **Language:** C#
* **Framework:** .NET Framework (Windows Forms)
* **Rendering:** Direct Bitmap manipulation translated to MemoryStreams for optimized real-time PictureBox updates.
* **Data Structures:** Custom Graph representation utilizing Vertices (`Wierzchołek`) and Edges (`Krawędź`) to map the movable paths of the grid.
* **Concurrency:** Multithreading implemented for the Automatic Mode to keep the UI responsive during heavy calculations.

---
> **Authors:** Grzegorz Lademann & Jakub Lidzbarski
