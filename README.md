# Yu-Ru Chen

**M.S. Student in Electrical Engineering**  
National Chi Nan University, Taiwan

Robotics · Autonomous Navigation · Computer Vision · Optimization

---

## About Me

I am a master's student in Electrical Engineering at National Chi Nan University (NCNU), focusing on robotics, autonomous navigation, path planning, and optimization.

My current research focuses on developing an autonomous smart shopping cart that integrates global path planning, human following, obstacle avoidance, and multi-target route optimization.

I am particularly interested in connecting mathematical algorithms with practical robotic systems.

## Research Interests

- Autonomous Mobile Robots (AMRs)
- Global Path Planning and Route Optimization
- Computer Vision and Person Tracking
- Motion Planning and Optimization-Based Control
- ROS 2, Nav2, and Mobile Robot Integration

## Technical Skills

| Category | Technologies |
| :--- | :--- |
| Programming | Python, MATLAB |
| Computer Vision | YOLO, OpenCV, CNN |
| Path Planning | A*, Dijkstra |
| Optimization | GA, GLS, 2-opt, Quadratic Programming |
| Dynamic Programming | Held–Karp |
| Development Tools | Git, GitHub, Ubuntu, WSL2 |
| Currently Learning | ROS 2, Nav2, SLAM, Person Re-identification |

---

## Featured Projects

### 01 — Smart Shopping Cart Global Planner

[View Repository](https://github.com/chenyuru1102-ux/Smart-Shopping-Cart-Global-Planner) · [V2.0 Release](https://github.com/chenyuru1102-ux/Smart-Shopping-Cart-Global-Planner/releases/tag/v2.0)

Hierarchical path planning and multi-target route optimization for autonomous shopping carts.

- A* and Dijkstra shortest-path search
- Greedy, 2-opt, GA, and GLS optimization
- Held–Karp exact solver for optimality validation
- 400 simulated shopping tasks
- GLS achieved a 100% optimal-solution rate on the evaluated static-map benchmark
- Interactive simulation and automated testing

**Technologies:** Python, Graph Search, Metaheuristics, Dynamic Programming

### 02 — YOLO Vehicle Detection

[View Repository](https://github.com/chenyuru1102-ux/vehicle-detection)

Computer vision project focused on vehicle detection using YOLO.

**Technologies:** Python, YOLO, OpenCV, Deep Learning

### 03 — QP-Based Vehicle Speed Planning

[View Repository](https://github.com/chenyuru1102-ux/QP-Based-Vehicle-Speed-Planning)

Optimization-based vehicle speed planning using quadratic programming, balancing speed tracking, smoothness, and motion constraints.

**Technologies:** MATLAB, Quadratic Programming, Numerical Optimization

---

## Current Research

### Autonomous Smart Shopping Cart

The proposed robotic system integrates two operating modes:

- Navigation Mode: Guide customers to selected product locations.
- Person Following Mode: Track and follow a designated customer.

```mermaid
flowchart TD
    A[Smart Shopping Cart] --> B[Navigation Mode]
    A --> C[Person Following Mode]
    B --> D[GLS Route Optimization]
    D --> E[A* Path Planning]
    C --> F[RGB Camera and Person Tracking]
    F --> G[Target Identification]
    E --> H[Motion Control]
    G --> H
    I[2D LiDAR and Obstacle Avoidance] --> H
    H --> J[Mobile Robot Platform]
```

The current work focuses on simulation and algorithm validation, with physical robot integration planned as the next research stage.

## Research Roadmap

- [x] Dijkstra and A* comparison
- [x] Multi-target route optimization
- [x] Exact-solver benchmark validation
- [x] Interactive planning simulation
- [x] Vehicle detection
- [x] QP-based vehicle speed planning
- [ ] Person tracking and re-identification
- [ ] RGB camera and LiDAR fusion
- [ ] ROS 2 and Nav2 integration
- [ ] TurtleBot3 autonomous navigation
- [ ] Physical smart shopping cart demonstration

---

## Academic Background

**National Chi Nan University**  
Master's Program in Electrical Engineering

Research areas: Robotics, Autonomous Systems, Computer Vision, and Optimization.

---

*From mathematical algorithms to autonomous robotic systems.*
