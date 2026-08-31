# BEL Problem Statement — Problem Understanding and Proposed Approach

## 1. What is the Problem?

The problem statement focuses on developing a **vision-based autonomous navigation system for an Unmanned Ground Vehicle (UGV)** operating in outdoor environments where GPS may be unavailable or unreliable.

Outdoor environments introduce several challenges, including:

* Unstructured and unpredictable terrain
* Obstacles such as rocks, trees, and ditches
* Changing illumination and environmental conditions
* Unexpected obstacles appearing during navigation
* Lack of reliable GPS information

The system is therefore expected to use **camera-based perception as the primary sensing modality** to understand the environment and enable autonomous navigation.

The problem can be divided into three major challenges:

1. **Path Detection** — identifying traversable regions and distinguishing them from hazards.
2. **Visual Localization** — estimating the UGV's position and orientation without GPS.
3. **Collision Avoidance** — dynamically modifying the vehicle's path when obstacles are detected.

The final system should be capable of navigating the UGV **collision-free from a given starting point to a destination across outdoor scenarios**.

---

## 2. What are the Main Objectives?

The overall objective is to develop a software pipeline capable of performing autonomous navigation using visual information.

The major objectives are:

### Perception

Process camera data to identify:

* Traversable regions
* Obstacles
* Relevant environmental features

### Localization

Estimate the UGV's position and orientation using visual information through techniques such as visual odometry or Visual SLAM.

### Path Planning

Generate a route from the current position to the destination while considering the traversability and obstacles detected in the environment.

### Collision Avoidance

Continuously monitor the environment and modify the planned path when new obstacles or previously unknown hazards are encountered.

### Autonomous Execution

Convert the generated path into appropriate motion commands for the UGV and allow it to reach the destination without collision.

The overall system can therefore be represented as:

```mermaid
flowchart LR
A[Camera Input] --> B[Visual Perception]
B --> C[Traversability + Obstacles]
C --> D[World / Cost Representation]
D --> E[Localization]
E --> F[Path Planning]
F --> G[Motion / Collision Avoidance]
G --> H[UGV Control]
H --> I[Navigation]
```

---

## 3. What is our Proposed Idea?

Our initial approach is to use a **hierarchical navigation architecture**, separating global path planning from local motion planning and collision avoidance.

The perception module will provide information about the environment, including obstacles and traversable regions. This information can then be converted into a representation such as a **cost map**, where different regions have different traversal costs.

For example:

* Free and traversable terrain → Low cost
* Difficult or uncertain terrain → Higher cost
* Obstacles → Very high / non-traversable cost

A **global planner** can then use this representation to determine a route from the starting position to the destination.

A **local planner** will operate on the robot's immediate surroundings and generate feasible motion while considering newly detected obstacles and changes in the environment.

The proposed architecture is:

```mermaid
flowchart TD
A[Camera] --> B[Perception]
B --> C[Obstacle Detection]
B --> D[Traversability Detection]
C --> E[Local Environment Representation]
D --> E
E --> F[Cost Map]
F --> G[Global Path Planner]
G --> H[Global Path]
H --> I[Local Motion Planner]
E --> I
I --> J[Collision Checking]
J --> K[Feasible Motion]
K --> L[UGV Controller]
L --> M[Robot]
M --> A
```

The initial implementation will use established planning methods as a baseline. More advanced approaches can be investigated after the baseline system is functional.

---

## 4. Why are we Choosing this Approach?

The proposed architecture separates two different planning requirements.

### Global Planning

The global planner answers:

> **How should the robot reach the destination?**

It considers the larger environment and produces a route toward the goal.

### Local Planning

The local planner answers:

> **How should the robot move through its immediate surroundings while following the global route?**

This distinction is important because outdoor environments are dynamic and partially unknown.

A path that was valid when initially generated may become invalid when:

* A new obstacle is detected
* The perception system identifies previously unknown terrain
* The robot's estimated position changes
* The environment changes

A hierarchical architecture allows the system to retain the overall objective while continuously adapting the immediate motion of the robot.

Additionally, beginning with classical planning methods provides a measurable baseline. This allows us to evaluate whether more complex learning-based approaches actually provide an improvement in planning time, robustness, or navigation success.

---

## 5. How Would We Implement the Idea?

The implementation will be divided into several stages.

### Stage 1 — Perception Interface

The perception module will process camera data and provide information about:

* Obstacles
* Traversable regions
* Relevant environmental features

The exact representation will depend on the output of the perception module.

### Stage 2 — Environment Representation

The detected information will be converted into a representation suitable for planning.

An initial possibility is a **2D cost map** representing the traversability of the environment.

This representation should be updated as new camera observations become available.

### Stage 3 — Localization

The localization module will estimate the current UGV pose:

```text
(x, y, θ)
```

using visual odometry or Visual SLAM.

### Stage 4 — Global Path Planning

A global planner will generate a route from the current position to the destination.

Possible initial algorithms include:

* A*
* Dijkstra
* Other graph/search-based planners

The algorithm will initially be selected based on planning time, path quality, and suitability for the generated environment representation.

### Stage 5 — Local Motion Planning

The local planner will generate short-horizon feasible motions while considering:

* Current robot velocity
* Robot dimensions
* Nearby obstacles
* Global path
* Current robot pose

### Stage 6 — Collision Checking

Candidate trajectories will be checked against the current environment representation.

Trajectories that intersect obstacles or unsafe regions will be rejected.

### Stage 7 — Control

The selected trajectory will be converted into appropriate velocity commands for the UGV.

### Stage 8 — Replanning

As new visual observations are received, the environment representation will be updated.

If the existing path becomes invalid, the system will perform local or global replanning as required.

---

## 6. What are the Current Limitations?

The proposed architecture is currently a **baseline design**, and several aspects still need to be experimentally evaluated.

### Perception Dependency

The planner is dependent on the quality of the perception system. Incorrect obstacle or traversability detection can result in an incorrect planning environment.

### Visual Localization

Visual odometry and Visual SLAM can suffer from drift, particularly under:

* Poor illumination
* Motion blur
* Lack of visual features
* Repetitive environments

### Terrain Understanding

Camera-based perception may not reliably determine physical properties such as:

* Terrain hardness
* Slopes
* Ground stability
* Wheel traction

A visually traversable region may therefore not always be physically traversable.

### Dynamic Environments

Unexpected obstacles may appear after a global path has been generated. The local planner must therefore operate continuously rather than relying on a single planning step.

### Computational Constraints

The perception, localization, mapping, planning, and control modules must operate within the computational limitations of an edge-based robotic system.

### Simulation-to-Real Transfer

A solution that performs well in simulation may experience different behaviour on a physical UGV because of:

* Sensor noise
* Wheel slip
* Actuator limitations
* Control latency
* Uneven terrain

These limitations will be investigated through experimentation rather than assumed to be solved beforehand.

---

# 7. My Individual Contribution — Path and Motion Planning

My primary responsibility in the project will be the **path-planning and motion-planning components** of the navigation pipeline.

The other modules will provide the information required by the planner, while my responsibility will be to convert that information into a safe and executable motion.

My planned pipeline is:

```mermaid
flowchart TD
A[Perception Output] --> B[Environment / Cost Representation]
C[UGV Current Pose] --> D[Planning]
B --> D
D --> E[Global Path]
E --> F[Local Motion Planning]
B --> F
F --> G[Collision Checking]
G --> H[Feasible Trajectory]
H --> I[UGV Controller]
```

I will initially focus on understanding and implementing the following components:

1. Configuration and state representation
2. Environment representation for planning
3. Global path planning
4. Local motion planning
5. Collision checking
6. Trajectory generation
7. Replanning

The initial implementation will use established algorithms to create a reliable baseline. After the baseline is functional, performance can be evaluated using metrics such as:

* Navigation success rate
* Collision rate
* Path length
* Planning time
* Replanning time
* Goal-reaching accuracy
* Computational requirements

Based on the observed limitations, improvements or alternative planning approaches can then be investigated.

---

## Overall Team Architecture

The current understanding of the complete system is:

```mermaid
flowchart LR
A[Camera] --> B[Perception]
B --> C[Environment Representation]
B --> D[Visual Localization]
C --> E[Path Planning]
D --> E
E --> F[Motion Planning]
C --> F
F --> G[Control]
G --> H[UGV]
H --> A
```

The architecture is intentionally modular so that each component can be developed and evaluated independently while maintaining clearly defined interfaces between the modules.

The immediate objective is therefore **not to finalize every algorithm**, but to establish a functional baseline for the complete navigation pipeline and use experiments to determine which components require further improvement.
