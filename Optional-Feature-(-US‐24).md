# Journey Planner
▶️ [View Demo](https://www.youtube.com/shorts/fw1xoMsDkCI)

## Architecture: Journey Planner Integration

This section outlines how the Journey Planner feature integrates with the pre-existing Multistep Navigation system. The goal is to enable multi-stop journey planning while reusing the standard navigation components and maintaining a modular architecture through distinct layers.

### Architecture Overview

The integration uses a three-layer approach for separation of concerns:

* **`Journey Planning Layer`**: Handles the UI for creating journeys and optimizing the sequence of stops (e.g., `JourneyPlannerScreen`, `JourneyOptimizerService`).
* **`Navigation Orchestration Layer`**: Acts as an intermediary, translating the optimized multi-stop journey into standardized parameters the core navigation system understands (e.g., `NavigationOrchestrator`).
* **`Navigation Execution Layer`**: The existing system that processes standardized navigation requests and displays turn-by-turn directions (e.g., `NavigationPlanService`, `MultistepNavigationScreen`).

### Integration Flow Diagram

The following diagram illustrates the sequence of interactions when navigating a planned journey:

![mermaid-diagram-2025-04-06-063004](https://github.com/user-attachments/assets/57984622-c2eb-4857-9614-43240c8f6211)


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
*TO VIEW LARGER : Right click +Open in new Tab*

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

## Distance Calculation Architecture

Calculating the distance between any two points is fundamental for the Nearest Neighbor algorithm. Given the diverse location types within the campus environment (indoor rooms, outdoor points, different buildings, different floors), a robust and maintainable approach is essential.

### The Challenge: Handling Diverse Route Combinations

The distance function must handle various scenarios seamlessly:
* Room-to-Room (Same Floor, Same Building)
* Room-to-Room (Different Floor, Same Building)
* Room-to-Room (Different Building)
* Room-to-Outdoor Location
* Outdoor Location-to-Outdoor Location
* And combinations thereof.

Implementing this with simple conditional logic would lead to complex, hard-to-maintain code.

### Solution: Combining Strategy and Decorator Patterns

To manage this complexity effectively, we employ a combination of two core design patterns:

1.  **Route Strategy Pattern:** Selects the overall calculation method based on the nature of the start and end points.
2.  **Route Step Decorator Pattern:** Breaks down complex calculations into reusable, composable steps.

---

### Route Strategy Pattern

**Purpose:** To define a family of algorithms (strategies) for calculating distance based on the high-level scenario and allow the system to select one dynamically at runtime.

**Implementation:**
We define distinct strategy classes, each responsible for a specific type of route calculation:
* `OutdoorRouteStrategy`: Handles paths primarily between outdoor locations or building entrances.
* `SameFloorSameBuildingRouteStrategy`: Handles paths within the same floor of a single building.
* `DifferentFloorSameBuildingRouteStrategy`: Handles paths between different floors within the same building (involving stairs/elevators).
* `MixedRouteStrategy`: Handles paths between buildings or between indoor and outdoor locations.

The main distance function analyzes the start and end points and selects the appropriate strategy to execute.

---

### Route Step Decorator Pattern

**Purpose:** To break down the potentially complex multi-step calculations within each strategy into smaller, independent, and reusable components (decorators). This avoids code duplication and enhances flexibility.

**Motivation:**
Many strategies share common calculation sub-steps. For example:
* Calculating the path from a room to the nearest stair/elevator/exit.
* Calculating the travel time/distance between building entrances (outdoor path).
* Calculating the path from a building entrance to a specific room.

**Implementation:**
Each distinct calculation step is encapsulated in its own Decorator class. These decorators wrap a base distance calculation object or each other. A Strategy is then configured by composing a specific chain of these decorators.

**Example (`DifferentFloorSameBuildingRouteStrategy` Composition):**
Instead of one monolithic function, this strategy might be composed by applying decorators sequentially:

1.  `CalculateRoomToVerticalTravelDecorator` (Path from start room to stairs/elevator)
2.  `CalculateVerticalTravelDecorator` (Time/distance using stairs/elevator between floors)
3.  `CalculateVerticalTravelToRoomDecorator` (Path from stairs/elevator on the destination floor to the end room)

Similarly, a `MixedRouteStrategy` might combine:
* `CalculateRoomToBuildingExitDecorator`
* `CalculateOutdoorTravelDecorator` (using data possibly shared with `OutdoorRouteStrategy`)
* `CalculateBuildingEntranceToRoomDecorator`

This approach allows strategies to mix and match the necessary calculation steps dynamically.

---

### Benefits of this Combined Approach

* **Flexibility & Scalability:** Easy to add new route types (Strategies) or new calculation steps (Decorators) without modifying existing, unrelated components (adheres to the Open/Closed Principle).
* **Maintainability:** Logic for each specific step or overall strategy is isolated, making code easier to understand, test, and debug.
* **Reusability:** Common calculation logic (e.g., outdoor pathfinding, indoor pathfinding to exit) is implemented once in a Decorator and reused by multiple Strategies.
* **Readability:** The composition of decorators within a strategy clearly outlines the sequence of calculations being performed.

---

### Implementation Diagram

This diagram illustrates how a context (e.g., the main distance service) uses the Strategy pattern to choose the overall approach (like `MixedRouteStrategy`), which in turn is composed of multiple Decorator steps to perform the detailed calculation.

![Diagram illustrating Strategy and Decorator patterns for route calculation](https://github.com/user-attachments/assets/b273f8b9-8dea-4ce6-aa98-207b8477111b)
*Strategy selects the method, Decorators build the steps*



---

### Testing the different strategies

In addition to individual unit tests, we validated each strategy's performance by testing it with multiple point sets. For instance, the video below illustrates a test of the `DifferentFloorSameBuilding` strategy. The input points are deliberately ordered to create a suboptimal sequence; however, the video clearly shows the system's ability to calculate and present the most efficient path.

[See Video of this test at this Link](https://www.youtube.com/shorts/MYOAEnmjM-A)
---
### Bad Weather Implementation

To provide navigation options suitable for inclement weather (e.g., snow, heavy rain, common in Montreal), the application allows users to prioritize indoor routes.

**User Preference:**
* A user setting allows selecting a preference for using indoor paths whenever feasible.

**Implementation & Behavior:**
* The `NavigationOrchestrator` component is responsible for adjusting the route based on this preference.
* When the "prefer indoors" setting is enabled:
    * The system identifies potential outdoor segments that can be bypassed using the campus tunnel network.
    * The displayed navigation steps are modified, replacing relevant outdoor directions with instructions to use specific tunnel segments.
    * These tunnel steps are typically indicated by a distinct icon in the UI.

**Current Limitations:**
Due to development time constraints, the current implementation has the following limitations:
* **Non-Interactive Tunnel Steps:** Clicking the tunnel icon or the tunnel direction step in the UI does not trigger any action (e.g., it won't display a detailed tunnel map).
* **Basic Guidance Only:** The system directs the user *to* use the tunnel but does not currently provide detailed indoor maps or turn-by-turn navigation *within* the tunnel system itself.
* **Future Enhancement:** More extensive support, such as interactive tunnel maps and indoor routing, was considered but deferred.

**Relevant UI:**
*This image shows the general screen context where the preference might be set or routes displayed*
Screenshot 1 | Screenshot 2
|---|---|
| <img src="https://github.com/user-attachments/assets/991ee196-47ef-4e8e-b00e-357d8e737ccf" alt="Screenshot_20250403-213805 - Task Selection View" width="300"> | <img src="https://github.com/user-attachments/assets/f0283171-3693-46dc-b5f2-171e285fe58d" alt="Screenshot_20250403-213809 - Optimized Path View" width="300"> |



