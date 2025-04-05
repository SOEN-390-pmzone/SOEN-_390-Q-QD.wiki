# Journey Planner

**The Journey Planner is the primary user interface for selecting tasks and optimizing the travel path between them.**

---

## Overview

This feature allows users to input a list of desired tasks (locations). The system then calculates an efficient route connecting these locations, considering factors like minimizing travel distance, potentially factoring in preferences like staying covered from bad weather (as discussed in the algorithm section).

The frontend involves several distinct UI components and leverages two custom hooks to manage state and logic.

* **UI Components:** [`JourneyPlannerScreen`, `InputTypeSwitcher`,`AddressSelector`,`BuildingRoomSelector`,`GenerateButton`,`LocationList`,`LocationSection`,`LocationTitleInput`,`PreferencesSection`]
* **Custom Hooks:** [`useJourneyPlanner`, `useBuildingRoomSelection`]

### Component Interaction Diagram

*This diagram shows the way the frontend components interact together*
![Component Interaction Diagram](https://github.com/user-attachments/assets/f52c3cc1-4226-42c2-b578-425aba89a500)


---

## User Interface (UI)

The Journey Planner screen provides controls for adding/removing tasks and initiating the path optimization.

### Screenshots

Screenshot 1 | Screenshot 2
|---|---|
| <img src="https://github.com/user-attachments/assets/6dd953ed-afb0-49de-92e6-fdb2c049eed9" alt="Screenshot_20250403-213805 - Task Selection View" width="300"> | <img src="https://github.com/user-attachments/assets/e7ae4667-bdf0-4ee9-9379-06be3c29d5c2" alt="Screenshot_20250403-213809 - Optimized Path View" width="300"> |
*The user can select Tasks from an outdoor address and give them a name*|*Also can add a task from the rooms and buildings of both campuses*

---

## Path Optimization Logic

Finding the most efficient path between multiple points is a classic computational challenge.

### Problem Definition: The Traveling Salesperson Problem (TSP)

The core requirement - finding the optimal way to visit a set of tasks - is a variation of the **Traveling Salesperson Problem (TSP)**.

* **Goal:** Find the shortest possible route that visits each location exactly once and returns to the origin point (or simply connects all points if not returning).
* **Complexity:** TSP is famously **NP-Hard**. This means finding the *guaranteed* optimal solution requires algorithms with exponential time complexity (e.g., `O(2^n)`), which becomes computationally infeasible for even moderately large sets of tasks.

### Algorithm Selection Rationale

Given the NP-Hard nature of TSP, we explored several approaches:

1.  **LLM Prompting:** Initial tests using Large Language Model prompts to determine the path proved unreliable, often returning inefficient routes even for known simple cases.
2.  **Exact Algorithms:** Algorithms guaranteeing optimality (like brute-force or dynamic programming variations) were deemed too slow due to their exponential complexity.
3.  **Heuristic/Approximation Algorithms:** These algorithms aim for a good, but not necessarily perfect, solution within a reasonable time frame.

> We opted for a known approximation algorithm to provide a practical balance between solution quality and computational performance.

### Chosen Algorithm: Nearest Neighbor (NN)

The **Nearest Neighbor (NN)** algorithm was selected for its balance of speed and reasonable path quality.

**How it Works:**
1.  Start at an arbitrary task (location).
2.  Repeatedly move to the nearest *unvisited* task.
3.  Continue until all tasks have been visited.

**Characteristics:**
* **Speed:** Provides a solution in polynomial time, typically **`O(n^2)`** (where `n` is the number of tasks). This is significantly faster than exact methods.
* **Guarantees:** Always finds a complete tour connecting all tasks.
* **Optimality:** Does *not* guarantee the absolute shortest path. The resulting path length is bounded and known to be at most `log(n)` times longer than the optimal path in the worst case.
* **Practicality:** Offers a good trade-off for our use case, providing fast results that are often close to optimal for typical scenarios.

**Alternatives Considered:**
* **Christofides Algorithm:** Offers a better worst-case approximation ratio (path length guaranteed to be within 1.5 times the optimal) but has a higher time complexity of **`O(n^3)`**. While acceptable, NN was chosen for its slightly better performance profile in the expected use cases.

#### NN Algorithm Flowchart

<img src="https://github.com/user-attachments/assets/33dc0193-7494-4e34-bcbe-2cc784dc8c80" alt="Nearest Neighbor Algorithm Flowchart" width="500">

* Visual representation of the Nearest Neighbor algorithm steps.*

### Sequence Diagram: Optimization Process

This Sequence diagram represents the use case: Find Optimal Path. In it, an user adds multiple location they need to visit. Our application then runs it through the NN algorithm thanks to our comprehensive `DistanceCalculator` function which takes into account all possible cases and edge scenarios. Finally, the optimized path is sent to be rendered to our MultiStepNavigationScreen.
* This is a great example of **Reusability** since MultiStepNavigation was part of a different feature (User Story 15). Yet thanks to its modular interface, we can render it to display the navigation steps for each optimal step.

![Journey Optimization Sequence Diagram](https://github.com/user-attachments/assets/48666111-9555-4d34-8e58-a0cee5b1da19)


---

## Testing the Algorithm

Robust testing ensures the algorithm behaves correctly under various conditions.

### Methodology

The core of the NN algorithm relies on accurately calculating the distance between any two tasks. Our testing strategy involved:

1.  Defining multiple geometric scenarios with a known or easily identifiable optimal path.
2.  Implementing unit tests corresponding to each scenario.
3.  Verifying that the algorithm produces the expected (or a logically sound) path for each case.

### Test Scenarios

We designed tests covering different spatial arrangements of points:

![Diagram showing various test path configurations: Collinear, Triangle, Square, Complex](https://github.com/user-attachments/assets/129724a4-9b2c-4ea2-97ca-06fb725e3760)
*Examples of test scenarios used to validate the NN algorithm.*

**Example Insight:**
* For the **Collinear Points** scenario (A, B, C, D in a line), the algorithm correctly identified that paths like A-C-D-B could be less efficient than a simple linear traversal like A-B-C-D or A-D-B-C (depending on exact distances and start point), demonstrating its ability to handle non-trivial distance comparisons.

### Test Results Snapshot

A corresponding test suite validates these scenarios automatically.

<img src="https://github.com/user-attachments/assets/5e46c410-60e1-4048-b5b7-02dccb6e710a" alt="Screenshot of Test Suite Results" width="500">

*This test snapshot validates the correct path is found*

## Distance Function and Route Strategy Design Pattern
![DecoratorandStrategy drawio (2)](https://github.com/user-attachments/assets/b273f8b9-8dea-4ce6-aa98-207b8477111b)



---