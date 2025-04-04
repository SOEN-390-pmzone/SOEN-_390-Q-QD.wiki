# Journey Planner
Journey Planner is the main screen where the user selects the list of tasks they wish to add to the optimizer to find the best path between them. 
This component is divided in multiple UI components and uses 2 custoom hook. 
![Untitled diagram-2025-04-04-013456](https://github.com/user-attachments/assets/f52c3cc1-4226-42c2-b578-425aba89a500)

## Sequence Diagram

![390JourneyOptimize drawio](https://github.com/user-attachments/assets/48666111-9555-4d34-8e58-a0cee5b1da19)
## JourneyPlanner Screen


Screenshot 1 | Screenshot 2
|---|---|
| <img src="https://github.com/user-attachments/assets/6dd953ed-afb0-49de-92e6-fdb2c049eed9" alt="Screenshot_20250403-213805" width="300"> | <img src="https://github.com/user-attachments/assets/e7ae4667-bdf0-4ee9-9379-06be3c29d5c2" alt="Screenshot_20250403-213809" width="300"> |

## Nearest Neighbor Algorithm for TSP
The requirements for this optinal feature are : Given a set of tasks the user might want to complete in or around campus, find the optimal way to visit these tasks while being covered against bad weather. We interpreted this as a variation on the Traveler Salesman Problem. This classic computer Science problem has been shown to be NP-Hard. Therefore, no algorithm we build can solve this in less than O(2^n). 

We explored the option of using LLM prompting techniques to determine which path to take. However, this was unreliable. When testing it with known valid results, the AI model would often return an inefficient path. Therefore, we decided to opt for a known algorithm to solve this problem.

The solution we chose was the Nearest Neighbor Algorithm. It is guaranteed to find to find a complete tour connecting all specified tasks. It works by starting at one task and iteratively selects the nearest unvisited task as the next destination until all tasks are included in the path.

The key benefit is speed. It provides a solution in polynomial time (typically O(n^2)), which is a significant improvement over the exponential time required for algorithms that guarantee optimality for this NP-hard problem.

The trade-off is that Nearest Neighbor does not guarantee optimality. The path it finds is often a reasonable approximation but might not be the shortest possible route. This optimal path guaranteed to be at most log(n) times longer than the optimal path. Given the constraints and the prior issues with LLM reliability, this solution provides a practical balance between solution quality and computational cost. We also explored other algorithms such as Christofides which had a linear ratio for how much worse it can be than the optimal solution. However, the solution would be found in cubic time O(n^3). This is still an acceptable solution; however, we ended up opting for NN

<img src="https://github.com/user-attachments/assets/33dc0193-7494-4e34-bcbe-2cc784dc8c80" alt="Untitled diagram-2025-04-04-043604" width="500">
