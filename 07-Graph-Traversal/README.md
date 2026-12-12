# Graph Traversal – BFS and DFS

## 1. Introduction

A graph is a non-linear data structure consisting of:

- **Vertices (V):** The nodes in a graph.
- **Edges (E):** The connections between vertices.

Graph traversal is the process of visiting vertices in a graph systematically.

The two fundamental graph traversal algorithms are:

1. Breadth-First Search (BFS)
2. Depth-First Search (DFS)

## 2. Graph Representation – Adjacency List

An adjacency list stores the neighbours of each vertex.

Example:

```cpp
vector<vector<int>> adj(5);

adj[0] = {1, 2};
adj[1] = {0, 3, 4};
adj[2] = {0, 4};
adj[3] = {1};
adj[4] = {1, 2};
```

For an undirected graph, every connection is represented in both directions.

For example, if 0 is connected to 1:
- `adj[0]` contains 1.
- `adj[1]` contains 0.

For a directed graph, connections are represented according to their direction.

## 3. Visited Array

A visited array keeps track of the vertices already explored.

```cpp
vector<bool> visited(n, false);
```

Why is it required?

- Prevents revisiting vertices.
- Avoids repeatedly exploring cycles.
- Ensures each vertex is processed only once in a standard traversal.

A vertex should be marked visited at the appropriate point in the traversal so it is not unnecessarily added or explored again.

## 4. Breadth-First Search (BFS)

### Concept

BFS explores a graph level by level.

It visits the immediate neighbours of a vertex before exploring vertices at the next level.

**Data structure used:** Queue (FIFO – First In, First Out).

### Algorithm

1. Create a visited array.
2. Create an empty queue.
3. Mark the starting vertex as visited and insert it into the queue.
4. While the queue is not empty:
   - Remove the front vertex.
   - Process the vertex.
   - Visit its unvisited neighbours.
   - Mark each neighbour visited and insert it into the queue.

### C++ Implementation

```cpp
void bfs(const vector<vector<int>>& adj, int start,
         vector<bool>& visited)
{
    queue<int> q;

    q.push(start);
    visited[start] = true;

    while(!q.empty())
    {
        int node = q.front();
        q.pop();

        cout << node << " ";

        for(int x : adj[node])
        {
            if(!visited[x])
            {
                visited[x] = true;
                q.push(x);
            }
        }
    }
}
```

### Important observation

Mark a vertex visited when inserting it into the queue, not when removing it.

This prevents the same vertex from being inserted multiple times through different neighbours.

### BFS use cases

- Shortest path in an unweighted graph.
- Level-order traversal.
- Finding connected components.
- Finding vertices reachable from a starting vertex.

## 5. Depth-First Search (DFS)

### Concept

DFS explores one path as deeply as possible before backtracking to explore another path.

**Data structure used:**
- Recursion (implicit call stack).
- Explicit stack (iterative DFS).

### A. Recursive DFS

#### Algorithm

1. Mark the current vertex as visited.
2. Process the vertex.
3. Iterate through its neighbours.
4. If a neighbour is unvisited, recursively call DFS on it.
5. When no unvisited neighbours remain, the function returns to its caller.

#### C++ Implementation

```cpp
void dfs(const vector<vector<int>>& adj, int node,
         vector<bool>& visited)
{
    visited[node] = true;
    cout << node << " ";

    for(int x : adj[node])
    {
        if(!visited[x])
        {
            dfs(adj, x, visited);
        }
    }
}
```

#### Understanding backtracking

Backtracking occurs when the current recursive call has no more unvisited neighbours to explore.

The function returns to its previous caller, which resumes checking its remaining neighbours.

Example:

`0 → 1 → 3`

When node 3 finishes exploring:
- DFS returns to node 1.
- Node 1 resumes its neighbour loop.
- DFS explores its next unvisited neighbour.

**Remember:** DFS = Go deep → Reach a dead end → Return → Explore another path.

### B. Iterative DFS

Instead of recursion, an explicit stack can be used.

**Data structure used:** Stack (LIFO – Last In, First Out).

#### Algorithm

1. Create a visited array and an empty stack.
2. Push the starting vertex.
3. While the stack is not empty:
   - Read the top vertex and pop it.
   - If it is already visited, skip it.
   - Otherwise, mark it visited and process it.
   - Push its unvisited neighbours.

#### C++ Implementation

```cpp
void iterativeDFS(const vector<vector<int>>& adj, int start)
{
    vector<bool> visited(adj.size(), false);
    stack<int> st;

    st.push(start);

    while(!st.empty())
    {
        int node = st.top();
        st.pop();

        if(!visited[node])
        {
            visited[node] = true;
            cout << node << " ";

            for(int x : adj[node])
            {
                if(!visited[x])
                {
                    st.push(x);
                }
            }
        }
    }
}
```

#### Important observation

This implementation marks a vertex visited when it is popped from the stack.

A vertex may be pushed more than once before its first processing. The visited check prevents it from being processed repeatedly.

An alternative is to mark vertices visited when pushing them, avoiding duplicate insertions.

## 6. BFS vs DFS

| Feature | BFS | DFS |
|---|---|---|
| Traversal | Level by level | Depth first |
| Data structure | Queue | Stack / recursion |
| Processing order | FIFO | LIFO |
| Shortest path | Finds shortest path in an unweighted graph | No shortest-path guarantee |
| Backtracking | Not the central mechanism | Natural with recursion |
| Time complexity | O(V + E) | O(V + E) |

The exact traversal order depends on the order in which neighbours are stored and processed.

## 7. Connected Components

### What is a connected component?

In an undirected graph, a connected component is a maximal group of vertices in which every vertex is reachable from every other vertex in that group.

A single BFS or DFS starting from one vertex explores only the vertices reachable from that starting vertex.

If the graph is disconnected, some vertices will remain unvisited.

### How do we count connected components?

Use an outer loop to check every vertex.

1. Initialise a visited array.
2. Iterate through all vertices.
3. If a vertex is already visited, skip it.
4. If it is unvisited:
   - Increment the component count.
   - Start BFS or DFS from that vertex.
   - Mark all reachable vertices visited.
5. Continue until all vertices have been checked.

### C++ Implementation using BFS

```cpp
int countComponents(const vector<vector<int>>& adj)
{
    int n = adj.size();
    int count = 0;

    vector<bool> visited(n, false);

    for(int i = 0; i < n; i++)
    {
        if(!visited[i])
        {
            count++;
            bfs(adj, i, visited);
        }
    }

    return count;
}
```

The BFS function must accept the shared visited array by reference. It must not create a new visited array for every call.

DFS can be used in exactly the same way.

### Example

Consider an undirected graph:

```text
0 -- 1 -- 2

3 -- 4

5 -- 6
```

The connected components are:

- Component 1: {0, 1, 2}
- Component 2: {3, 4}
- Component 3: {5, 6}

Answer: 3 connected components.

### Why does the outer loop not make the algorithm O(V²)?

The outer loop checks every vertex exactly once: O(V).

Across all BFS traversals:
- Every vertex is visited once.
- Every adjacency-list entry is examined once.

Total traversal cost: O(V + E).

Therefore, the overall time complexity is:

**O(V + E)**

For an undirected graph, each edge occurs twice in the adjacency lists, which does not change the asymptotic complexity.

## 8. Complexity Analysis

For adjacency-list representation:

| Algorithm | Time complexity | Auxiliary space |
|---|---|---|
| BFS | O(V + E) | O(V) |
| Recursive DFS | O(V + E) | O(V) |
| Iterative DFS | O(V + E) | O(V) |
| Count components using BFS/DFS | O(V + E) | O(V) |

The space complexity includes the visited array and the queue, stack, or recursion call stack. It excludes the graph representation and output.

## 9. Common Mistakes

1. Forgetting to initialise the visited array.
2. Marking vertices visited too late in BFS.
3. Forgetting to pass the shared visited array by reference when counting components.
4. Starting traversal from only one vertex and assuming the entire graph is connected.
5. Confusing an adjacency list with an adjacency matrix.
6. Adding an accidental semicolon after a `while` loop.

Example of a common mistake:

```cpp
while(!st.empty()); // Incorrect
```

The semicolon creates an empty loop.

## 10. Pattern Recognition

Think about BFS or DFS when a problem involves:

- Visiting or exploring connected nodes.
- Finding whether a path exists.
- Counting connected components.
- Exploring all reachable vertices.
- Traversing a network of relationships.
- Detecting whether all vertices are connected.

## 11. Revision Checklist

- [ ] Explain adjacency lists.
- [ ] Explain why a visited array is necessary.
- [ ] Implement BFS using a queue.
- [ ] Implement recursive DFS.
- [ ] Implement iterative DFS using a stack.
- [ ] Explain backtracking in recursive DFS.
- [ ] Differentiate BFS and DFS.
- [ ] Count connected components using BFS.
- [ ] Count connected components using DFS.
- [ ] Explain O(V + E) complexity.

---

## Learning takeaway

Focus on understanding the logic, not memorising the solution.

Consistency over speed. Progress over perfection.

One problem at a time. One pattern at a time.