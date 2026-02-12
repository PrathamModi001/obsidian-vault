For grid-based problems: **4-Step Mental Framework**
### 1. Identify the Movement Type

Determine how the "agent" is allowed to move. This dictates the formula for distance or the neighbors in a search.

- **4-Directional (Up, Down, Left, Right):** Use **Manhattan Distance**: $|x_2 - x_1| + |y_2 - y_1|$.
- **8-Directional (Include Diagonals):** Use **Chebyshev Distance**: $\max(|x_2 - x_1|, |y_2 - y_1|)$.
- **Any Direction (Euclidean):** Use $\sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2}$.
### 2. Define the Boundary & Constraints

Always validate if a move stays within the grid to avoid "Index Out of Bounds" errors.

- **Check:** `0 <= row < totalRows` and `0 <= col < totalCols`.
- **Obstacles:** Check if the cell value represents a wall or a visited path.

### 3. Choose the Algorithm

Match the problem's goal to a standard traversal technique:

- **Shortest Path (Unweighted):** Use **Breadth-First Search (BFS)**.
- **Path Finding (Weighted):** Use **Dijkstra** or **A***.
- **Connectivity/Islands:** Use **Depth-First Search (DFS)** or **Union-Find**.    
- **Optimization/Counting:** Use **Dynamic Programming (DP)**.


### 4. Implementation Helper: Direction Arrays

To avoid messy `if-else` blocks, use direction vectors to iterate through neighbors.

```cpp
// 4-directional move helper
int dRow[] = {-1, 1, 0, 0};
int dCol[] = {0, 0, -1, 1};

for(int i = 0; i < 4; i++) {
    int nextRow = currentRow + dRow[i];
    int nextCol = currentCol + dCol[i];
    // Now validate nextRow, nextCol...
}
```
