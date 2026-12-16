<h1>Problems</h1>

## Index

- [1. Leaf Layers](#1-leaf-layers)
- [2. Max Increasing Subsequence](#2-max-increasing-subsequence)
- [4. Knightly Number](#4-knightly-number)
- [5. All Trips](#5-all-trips)
- [6. Has Path Sum](#6-has-path-sum)
- [7. Knapsack](#7-knapsack)
- [8. Virus Spread](#8-virus-spread)
- [9. Positioning Plants](#9-positioning-plants)
- [10. Flatten Tree](#10-flatten-tree)
- [11. Best House Build](#11-best-house-build)
- [12. breaking boundaries](#12-breaking-boundaries)
- [13. Token Replace](#13-token-replace)
- [14. Token Transform](#14-token-transform)

## 1. Leaf Layers

**Problem:** Return the leaf nodes of a binary tree in successive layers, conceptually removing each layer before finding the next.

```text
        A
       / \
      B   C
     / \   \
    D   E   F
       /
      G

Output: [[D, G, F], [E, C], [B], [A]]
```
<img width="539" height="307" alt="image" src="https://github.com/user-attachments/assets/178ebfc5-5462-454f-80f8-4bf59848d643" />. 
<img width="539" height="379" alt="image" src="https://github.com/user-attachments/assets/f670bf90-01b9-4e65-937f-8f52c0cb6311" />. 
<img width="539" height="379" alt="image" src="https://github.com/user-attachments/assets/d8ecb236-b47b-4cb3-bf9b-eeb0f3346e3d" />. 

**Key idea:** Group nodes by **height**, not depth.

- **Depth:** distance from the root (top-down).
- **Height:** distance from the farthest leaf below the node (bottom-up).
- Each leaf has height 0. Its parent gets `1 + max(leftHeight, rightHeight)`.
- Use **post-order DFS**, so children are processed before parents.


```text
             A (3)
           /       \
        B (2)      C (1)
       /    \          \
    D (0)   E (1)      F (0)
              \
              G (0)

Layer 0: D, G, F
Layer 1: E, C
Layer 2: B
Layer 3: A
```

### Java solution

```java
public static <T> List<List<T>> leafLayers(Node<T> root) {
    List<List<T>> layers = new ArrayList<>();
    getHeight(root, layers);
    return layers;
}

private static <T> int getHeight(Node<T> root, List<List<T>> layers) {
    if (root == null) return -1;

    int leftHeight = getHeight(root.left, layers);
    int rightHeight = getHeight(root.right, layers);
    int height = 1 + Math.max(leftHeight, rightHeight);

    if (layers.size() == height) {
        layers.add(new ArrayList<>());
    }

    layers.get(height).add(root.val);
    return height;
}
```

**Complexity:** Time `O(n)`; auxiliary space `O(h)` for DFS, total space `O(n)` including output.

---


  
## 2. Max Increasing Subsequence

**Problem:** Return the length of the longest strictly increasing subsequence. Elements need not be contiguous.

```java
List<Integer> numbers = List.of(4, 18, 20, 10, 12, 15, 19);
Source.maxIncreasingSubseq(numbers); // -> 5
```

Longest subsequence: `[4, 10, 12, 15, 19]`.

### Approach — Recursive decision tree

- At each index, skip the current element or include it if it is greater than the previously selected element.
- Return the maximum of both choices.
- Track the previous selected index; `-1` means no selection yet.
<img width="809" height="505" alt="image" src="https://github.com/user-attachments/assets/dcd38a72-3106-494b-94ec-b12da33691a2" />


### Overlapping subproblems

- Memoize using the current index and previous selected index.
- Different decision paths can reach the same state.

<img width="660" height="555" alt="image" src="https://github.com/user-attachments/assets/812b05a6-8960-4b28-9285-2efb35f82f9a" />

### Java solution

```java
public static int maxIncreasingSubseq(List<Integer> numbers) {
    return dfs(numbers, 0, -1, new HashMap<>());
}

private static int dfs(List<Integer> numbers, int index, int prev,
                       Map<String, Integer> memo) {
    if (index == numbers.size()) return 0;

    String key = index + "--" + prev;
    if (memo.containsKey(key)) return memo.get(key);

    int skip = dfs(numbers, index + 1, prev, memo);

    int include = 0;
    if (prev == -1 || numbers.get(index) > numbers.get(prev)) {
        include = 1 + dfs(numbers, index + 1, index, memo);
    }

    int result = Math.max(skip, include);
    memo.put(key, result);
    return result;
}
```

**Complexity** (n = array length):
- Brute force: O(2^n) time, O(n) stack space.
- Memoized: O(n²) states, O(n²) time and space under constant-time key operations and random-access list assumptions. String key construction/hashing adds up to O(log n) character work per state in a digit-length analysis.

---

## 4. Knightly Number

**Problem:** Count the unique ways a knight can reach a target square on an `n × n` chessboard in exactly `m` moves. Revisiting squares is allowed, but moving out of bounds is not.

- n = board size
- m = number of moves
- kr, kc = starting row and column
- pr, pc = target row and column

```java
Source.knightlyNumber(8, 2, 4, 4, 5, 5); // -> 2
```

The two paths are via (3, 6) and (6, 3).

### Approach — Recursive decision tree

- Each state is represented by (m, kr, kc).
- Explore all eight possible knight moves and sum their results.
- Out of bounds: return 0.
- No moves remaining: return 1 if at the target, otherwise 0.

<img width="362" height="350" alt="image" src="https://github.com/user-attachments/assets/c47039ce-c0b1-4024-981d-e4c6ecd26a9c" />. 
<img width="575" height="224" alt="image" src="https://github.com/user-attachments/assets/07c64974-7a06-4843-9bf8-13b516e68012" />. 

### Overlapping subproblems

- Different paths can reach the same position with the same number of moves remaining.
- Memoize using `List.of(m, kr, kc)`.
- Do not use a visited set: revisiting positions is allowed.

<img width="569" height="383" alt="image" src="https://github.com/user-attachments/assets/bf89363a-b959-4c36-ab0a-510d56485a99" />. 
### Java solution

```java
public static int knightlyNumber(int n, int m, int kr, int kc, int pr, int pc) {
    return knightlyNumber(n, m, kr, kc, pr, pc, new HashMap<>());
}

public static int knightlyNumber(int n, int m, int kr, int kc, int pr, int pc, HashMap<List<Integer>, Integer> memo) {
    if (kr < 0 || kr >= n || kc < 0 || kc >= n) {
        return 0;
    }

    if (m == 0) {
        if (kr == pr && kc == pc) {
            return 1;
        } else {
            return 0;
        }
    }

    List<Integer> key = List.of(m, kr, kc);
    if (memo.containsKey(key)) {
        return memo.get(key);
    }

    List<List<Integer>> deltas = List.of(
        List.of(1, 2),
        List.of(1, -2),
        List.of(-1, 2),
        List.of(-1, -2),
        List.of(2, 1),
        List.of(2, -1),
        List.of(-2, 1),
        List.of(-2, -1)
    );

    int total = 0;
    for (List<Integer> delta : deltas) {
        int newRow = kr + delta.get(0);
        int newCol = kc + delta.get(1);
        total += knightlyNumber(n, m - 1, newRow, newCol, pr, pc, memo);
    }

    memo.put(key, total);
    return total;
}
```

**Complexity:**
- Brute force: O(8^m) time, O(m) stack space.
- Memoized: O(m × n²) time and space, with eight moves per state.

---

## 5. All Trips

**Problem:** Given directed bus routes, return all possible trips from a starting station to an ending station. The graph is acyclic (DAG).

### Approach — DFS + Backtracking

- Build a directed adjacency list.
- Maintain a single mutable current path.
- On reaching the destination, copy the current path into the result and return.
- For each neighbour, add it to the path, recurse, and remove the last element (backtrack).
- No visited set is needed because the graph is acyclic.

<img width="603" height="367" alt="image" src="https://github.com/user-attachments/assets/b5a7fe1a-3601-4ca9-aae3-d1df00c6f480" />.

### Java solution

```java
import java.util.*;

class Source {
    public static List<List<String>> allTrips(List<List<String>> routes,
                                             String startStation, String endStation) {
        Map<String, List<String>> graph = prepareGraph(routes);
        List<List<String>> allTrips = new ArrayList<>();
        List<String> currentTrip = new ArrayList<>();
        currentTrip.add(startStation);

        dfs(graph, startStation, endStation, allTrips, currentTrip);
        return allTrips;
    }

    private static void dfs(Map<String, List<String>> graph,
                            String src, String dst,
                            List<List<String>> allTrips,
                            List<String> currentTrip) {
        if (src.equals(dst)) {
            allTrips.add(new ArrayList<>(currentTrip));
            return;
        }

        for (String neighbour : graph.getOrDefault(src, List.of())) {
            currentTrip.add(neighbour);
            dfs(graph, neighbour, dst, allTrips, currentTrip);
            currentTrip.remove(currentTrip.size() - 1);
        }
    }

    private static Map<String, List<String>> prepareGraph(List<List<String>> routes) {
        Map<String, List<String>> graph = new HashMap<>();

        for (List<String> route : routes) {
            String start = route.get(0);
            String dest = route.get(1);
            graph.computeIfAbsent(start, k -> new ArrayList<>()).add(dest);
        }

        return graph;
    }
}
```

<img width="512" height="359" alt="image" src="https://github.com/user-attachments/assets/9fb71b7c-2a69-4176-8e4b-e67e98b61eda" />. 

### Alternative approach — Bottom-up path construction

- Recursively obtain all paths from each neighbour to the destination.
- Append the current station to each returned path.
- Reverse each completed path at the end.
- Backtracking is preferable: avoids intermediate result lists and final path reversal.
- Use `equals()` for string comparison, and `getOrDefault()` for missing adjacency lists.
- Removing the last element by index is O(1) for an ArrayList, unlike `remove(Object)`.

**Complexity:**
- n = number of stations
- e = number of routes
- Time: O(n × 2ⁿ)
- Output space: O(n × 2ⁿ)

A DAG can have exponentially many paths (O(2ⁿ)), and copying each path takes up to O(n) time.

### Why there are exponentially many paths

```text
A -> B, C, D, E
B -> C, D, E
C -> D, E
D -> E
E -> (none)
```

Each intermediate station (B, C, D) can be included or excluded in a trip from A to E. This gives 2³ = 8 possible trips. In general, a complete DAG with n stations has 2ⁿ⁻² paths between its first and last stations.

---

## 6. Has Path Sum

**Problem:** Determine whether a binary tree has a root-to-leaf path whose node values sum to the target.

### Example

```java
Node<Integer> a = new Node<>(3);
Node<Integer> b = new Node<>(11);
Node<Integer> c = new Node<>(4);
Node<Integer> d = new Node<>(4);
Node<Integer> e = new Node<>(-2);
Node<Integer> f = new Node<>(1);

a.left = b;
a.right = c;
b.left = d;
b.right = e;
c.right = f;

//       3
//    /    \
//   11     4
//  / \      \
// 4   -2     1

hasPathSum(a, 8); // -> true
```

### Approach — DFS

- Subtract the current node's value from the target before recursing.
- At a leaf node, return true if its value equals the remaining target.
- Return true if either subtree contains a valid path.
- Do not stop when the remaining target becomes negative, as node values can be negative.

<img width="704" height="336" alt="image" src="https://github.com/user-attachments/assets/c62bad7c-d74a-4815-aa42-cb806ad88fe7" />. 

### Java solution

```java
public static boolean hasPathSum(Node<Integer> root, int target) {
    if (root == null) {
      return false;
    }

    if (root.left == null && root.right == null && root.val == target) {
      return true;
    }

    return hasPathSum(root.left,target-root.val) || hasPathSum(root.right,target-root.val);
}
```

**Complexity:**
- n = number of nodes
- h = height of the tree
- Time: O(n) — each node is visited at most once.
- Space: O(h) — recursive call stack; O(n) in the worst case.

---

## 7. Knapsack

- Problem Statement 
<img width="734" height="268" alt="image" src="https://github.com/user-attachments/assets/f22487dd-aa0b-47fb-8a28-608e56c14b0d" />

  
- Approach - Recursive decision tress with Bases cases
<img width="649" height="329" alt="image" src="https://github.com/user-attachments/assets/525400d6-ebfb-4f34-b06a-931834df5b96" />

- Time and Space Complexity
<img width="674" height="390" alt="image" src="https://github.com/user-attachments/assets/fb59603c-211a-4c06-a671-976d6351bf59" />

### Solution 1 — Handle invalid states (my approach)

```java
public static int knapsack(List<Integer> values, List<Integer> weights, int weightLimit) {
    return knapsack(values,weights,weightLimit,0,new HashMap<>());
}

private static int knapsack(List<Integer> values, List<Integer> weights, int weightLimit,int index,Map<String,Integer> memo){
    if(weightLimit < 0) return -1;
    if(index == values.size()) return 0;

    String key = weightLimit+ "--" + index;
    if(memo.containsKey(key)) return memo.get(key);

    int valueWithoutItem = knapsack(values,weights,weightLimit,index+1,memo);
    int valueWithItem = knapsack(values,weights,weightLimit-weights.get(index),index+1,memo);

    if(valueWithItem >= 0){
        valueWithItem = valueWithItem + values.get(index);
    }else
        valueWithItem = -1;

    int max = Math.max(valueWithoutItem,valueWithItem);
    memo.put(key,max);
    return max;
}
```

### Solution 2 — Avoid invalid states

```java
public static int knapsack(List<Integer> values, List<Integer> weights, int weightLimit) {
    return knapsack(values, weights, weightLimit, 0, new HashMap<>());
}

private static int knapsack(List<Integer> values, List<Integer> weights,
                            int weightLimit, int index, Map<String, Integer> memo) {
    if (index == values.size()) return 0;

    String key = weightLimit + "--" + index;
    if (memo.containsKey(key)) return memo.get(key);

    int without = knapsack(values, weights, weightLimit, index+1, memo);

    int with = 0;
    if (weightLimit >= weights.get(index)) {
        with = values.get(index) +
               knapsack(values, weights, weightLimit-weights.get(index), index+1, memo);
    }

    int max = Math.max(with, without);
    memo.put(key, max);
    return max;
}
```

- Solution 1 checks for invalid capacity after making the recursive call.
- Solution 2 checks whether the item fits before making the recursive call.

**Complexity (both solutions):**
- n = number of items
- w = weight limit
- Time: O(nw)
- Space: O(nw)

---

## 8. Virus Spread

**Problem:** Given a grid where 0 represents empty space, 1 represents a clean computer, and 2 represents an infected computer, determine the number of hours required to infect all computers. Every hour, infected computers spread the virus to adjacent clean computers (up, down, left, right). Return -1 if any computer cannot be infected.

### Example

```java
List<List<Integer>> grid = List.of(
    List.of(1,1,1),
    List.of(0,1,0),
    List.of(0,1,2)
);
virusSpread(grid); // -> 4
```

### Approach — Multi-source BFS

- Add all initially infected computers to the queue with hour 0.
- Count the clean computers.
- Store row, column and elapsed hours together in each queue entry.
- For each adjacent clean, unvisited computer, mark it visited, enqueue it with hours + 1, and decrement the clean count.
- If any clean computers remain, return -1; otherwise return the last elapsed hour.
- Use a visited set instead of modifying the input grid.

**Key pattern:** Store elapsed time alongside each node in the queue to avoid explicit level-wise BFS traversal.

<img width="713" height="335" alt="image" src="https://github.com/user-attachments/assets/b85698cd-b785-4a25-9d95-a6b04e30acff" />. 
<img width="734" height="333" alt="image" src="https://github.com/user-attachments/assets/c2a2e6f9-8dfb-4b11-8829-88ebd4aa33e8" />. 
<img width="196" height="194" alt="image" src="https://github.com/user-attachments/assets/fa92a02b-a571-4cfd-a314-197a9dbdd6b7" />

### Java solution

```java
public static int virusSpread(List<List<Integer>> grid) {
    Queue<List<Integer>> queue = new ArrayDeque<>();
    Set<List<Integer>> visited = new HashSet<>();
    int cleanCount = 0;

    for (int r = 0; r < grid.size(); r++) {
        for (int c = 0; c < grid.get(r).size(); c++) {
            if (grid.get(r).get(c) == 2) {
                queue.add(List.of(r, c, 0));
                visited.add(List.of(r, c));
            } else if (grid.get(r).get(c) == 1) {
                cleanCount++;
            }
        }
    }

    int hours = 0;
    int[][] directions = {{-1,0}, {1,0}, {0,-1}, {0,1}};

    while (!queue.isEmpty()) {
        List<Integer> curr = queue.poll();

        int row = curr.get(0);
        int col = curr.get(1);
        hours = curr.get(2);

        for (int[] dir : directions) {
            int r = row + dir[0];
            int c = col + dir[1];

            if (r < 0 || r >= grid.size() ||
                c < 0 || c >= grid.get(r).size()) continue;

            if (grid.get(r).get(c) != 1) continue;
            if (visited.contains(List.of(r,c))) continue;

            visited.add(List.of(r,c));
            queue.add(List.of(r,c,hours+1));
            cleanCount--;
        }
    }

    return cleanCount == 0 ? hours : -1;
}
```

**Complexity:**
- r = number of rows
- c = number of columns
- Time: O(r × c)
- Space: O(r × c)

Each computer is enqueued at most once.

---

## 9. Positioning Plants

<img width="738" height="696" alt="Positioning Plants Problem" src="https://github.com/user-attachments/assets/d0404940-bb59-4bd8-b036-3ae595209596" />

---
### Recursion Tree - Brute Force approach
<img width="572" height="425" alt="Recursion Tree" src="https://github.com/user-attachments/assets/6aa2477e-cd8b-453b-9b2e-6927f6b9bd37" />

---
### Overlapping Subproblems

<img width="545" height="420" alt="Overlapping Subproblems 1" src="https://github.com/user-attachments/assets/edcadda0-86cc-47c8-972e-d01c03b748e4" />

<img width="517" height="425" alt="Overlapping Subproblems 2" src="https://github.com/user-attachments/assets/2853edc5-baeb-4442-bdb2-ffc587373f82" />

---

### Final Solution
<img width="953" height="461" alt="Solution" src="https://github.com/user-attachments/assets/e63ac178-c1e1-4998-9e9f-b44c3b330886" />

---
## 10. Flatten Tree

**Problem:** Flatten a binary tree **in place** into a right-linked list in **pre-order (root → left → right)**. Use the existing nodes: every `left` pointer must be `null`, each `right` pointer points to the next node, and `flattenTree` must return the original root.

### Example — Before and after

```text
Before:                    After:

       A                   A → B → C → D → E → F → null
      / \
     B   E                 All left pointers = null
    / \   \
   C   D   F
```

**Expected list:** `A → B → C → D → E → F`. All left pointers are `null`. Each solution below is an **alternative implementation** of `flattenTree`.

### Solution 1 — Iterative pre-order DFS (stack) — preferred for interviews

**Idea:** Standard pre-order DFS: push **right first, then left** so that the left node is processed next. Use `prev` to connect the visited nodes, and clear the original pointers. Push children **before** clearing pointers.

```text
Stack (top first)        Flattened list
[A]                      empty
[B, E]                   A
[C, D, E]                A → B
[D, E]                   A → B → C
[E]                      A → B → C → D
[F]                      A → B → C → D → E
[]                       A → B → C → D → E → F
```

<img width="590" height="340" alt="image" src="https://github.com/user-attachments/assets/662981e7-b354-4869-bc9f-4ebde727e99c" />
<img width="612" height="396" alt="image" src="https://github.com/user-attachments/assets/c818e8b0-bc9e-4397-8c34-44aef3eb0f75" />. 
<img width="629" height="379" alt="image" src="https://github.com/user-attachments/assets/1e57c76a-1d1a-4db4-9437-83b35e11ef40" />. 

```java
import java.util.ArrayDeque;
import java.util.Deque;

public static Node<String> flattenTree(Node<String> root) {
    if (root == null) return null;

    Deque<Node<String>> stack = new ArrayDeque<>();
    stack.push(root);
    Node<String> prev = null;

    while (!stack.isEmpty()) {
        Node<String> current = stack.pop();

        if (prev != null) prev.right = current;
        prev = current;

        if (current.right != null) stack.push(current.right);
        if (current.left != null) stack.push(current.left);

        current.left = null;
        current.right = null;
    }

    return root;
}
```

**Complexity:** Time `O(n)`; auxiliary space `O(h)` for the DFS stack (`O(n)` worst case), where `h` is tree height.

### Solution 2 — Recursive post-order (return the tail)

**Idea:** Flatten the left and right subtrees first. The head of each flattened subtree is still `root.left` or `root.right`; the **tail** is the missing information, so the helper returns it. Attach `leftTail.right` to the original right-subtree head, then move the flattened left subtree to `root.right`.

```text
1. After recursive calls:

           A
          / \
         B   E → F (rightTail)
         ↓
         C → D (leftTail)
   (B → C → D uses right pointers)

2. leftTail.right = root.right:

   B → C → D → E → F

3. root.right = root.left; root.left = null:

   A → B → C → D → E → F

4. Return F (the tail).
```

```java
public static Node<String> flattenTree(Node<String> root) {
    flatten(root);
    return root;
}

// Returns the tail of the flattened subtree.
private static Node<String> flatten(Node<String> root) {
    if (root == null) return null;

    Node<String> leftTail = flatten(root.left);
    Node<String> rightTail = flatten(root.right);

    if (leftTail != null) {
        leftTail.right = root.right;
        root.right = root.left;
        root.left = null;
    }

    if (rightTail != null) return rightTail;
    if (leftTail != null) return leftTail;
    return root;
}
```

**Why a helper?** Public `flattenTree` must return the **head** (original root), while recursive `flatten` returns the **tail** to avoid scanning for it.

**Complexity:** Time `O(n)`; auxiliary space `O(h)` recursion stack (`O(n)` worst case).

### Solution 3 — Morris-style pointer rewiring (constant extra space)

**Idea:** At each `curr`, if a left subtree exists, find the rightmost node of that left subtree (`tail`). Attach the original right subtree to `tail.right`, then move the left subtree to `curr.right` and clear `curr.left`. Continue along `curr.right`.

```text
1. curr = A; find rightmost node D in A.left:

       A
      / \
     B   E
    / \   \
   C   D   F

2. Attach D.right = E, then move A.left to A.right:

   A → B → D → E → F
      /
     C

3. curr = B; tail = C.
   Attach C.right = D, then move B.left to B.right:

   A → B → C → D → E → F

4. Remaining nodes have no left child. Continue right.
```

```java
public static Node<String> flattenTree(Node<String> root) {
    Node<String> curr = root;

    while (curr != null) {
        if (curr.left != null) {
            Node<String> tail = curr.left;
            while (tail.right != null) {
                tail = tail.right;
            }

            tail.right = curr.right;
            curr.right = curr.left;
            curr.left = null;
        }
        curr = curr.right;
    }

    return root;
}
```

**Complexity:** Time `O(n)` (each node/right-link is traversed a constant number of times across the scan and outer traversal); auxiliary space `O(1)`.

### Interview comparison

| Approach | Time | Auxiliary space | Takeaway |
|---|---|---|---|
| Stack / iterative DFS | `O(n)` | `O(h)` | **Easiest to derive** from normal pre-order traversal |
| Recursive / tail return | `O(n)` | `O(h)` | Return information the parent needs to reconnect subtrees |
| Morris-style rewiring | `O(n)` | `O(1)` | Best space usage, but trickier to derive |

**Remember:** The required order is `root → left → right`; flattening changes pointers, not node values.

---

## 11. Best House Build

**Problem:** Given a grid, find an empty space (0) with the minimum **sum of shortest walking distances** to all houses (1). Trees (2) and houses block traversal: you can walk only on empty spaces, moving up, down, left, or right. Return `-1` if no empty space can reach every house.

```text
0 = empty space, 1 = house, 2 = tree

Grid:
1 0 0 0 1
0 0 0 0 0
0 0 2 0 0

For any candidate empty cell, run BFS to find the distance to each house.
```

### Solution 1 — BFS from every empty space

1. Collect the coordinates of all empty cells and count the houses.
2. For each empty cell, run BFS, allowing traversal **only through empty cells**.
3. Keep `(row, col, distance)` in the queue, where `distance` is the number of steps from the candidate starting cell.
4. When a house is discovered, add `distance + 1` to the total and increment `housesReached`. Do not enqueue houses.
5. A candidate is valid only if `housesReached == houseCount`. Return the smallest valid total, or `-1`.

**Important:** Mark coordinates visited **when enqueuing/discovering them**, not when dequeuing. This prevents duplicate BFS entries and ensures the first discovered distance is shortest.

<img width="319" height="291" alt="image" src="https://github.com/user-attachments/assets/012a0cb5-48ed-4db6-a9fc-907f007df571" />. 
<img width="404" height="308" alt="image" src="https://github.com/user-attachments/assets/583ee97b-d330-41a2-8bbc-a5b52c4c236d" />. 
<img width="564" height="289" alt="image" src="https://github.com/user-attachments/assets/d362b4e0-168b-4c9e-97d4-41ab9eab289b" />. 



### Java solution

```java
import java.util.*;

class Source {
    public static int bestHouseBuild(List<List<Integer>> grid) {
        List<List<Integer>> emptyPositions = new ArrayList<>();
        int houseCount = 0;

        for (int i = 0; i < grid.size(); i++) {
            for (int j = 0; j < grid.get(i).size(); j++) {
                if (grid.get(i).get(j) == 1) houseCount++;
                if (grid.get(i).get(j) == 0) emptyPositions.add(List.of(i, j));
            }
        }

        int bestHouseBuildDist = Integer.MAX_VALUE;
        for (List<Integer> pos : emptyPositions) {
            int totalDist = bfs(grid, pos.get(0), pos.get(1), houseCount);
            if (totalDist != -1) {
                bestHouseBuildDist = Math.min(bestHouseBuildDist, totalDist);
            }
        }

        return bestHouseBuildDist == Integer.MAX_VALUE ? -1 : bestHouseBuildDist;
    }

    private static int bfs(List<List<Integer>> grid, int row, int col, int houseCount) {
        int visitedHouses = 0;
        int totalDist = 0;
        Set<List<Integer>> visitedPos = new HashSet<>();
        Queue<List<Integer>> queue = new ArrayDeque<>();

        queue.add(List.of(row, col, 0));
        visitedPos.add(List.of(row, col));

        int[][] dirs = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};

        while (!queue.isEmpty()) {
            List<Integer> node = queue.remove();
            int iRow = node.get(0);
            int iCol = node.get(1);
            int dist = node.get(2);

            for (int[] dir : dirs) {
                int nRow = iRow + dir[0];
                int nCol = iCol + dir[1];
                List<Integer> next = List.of(nRow, nCol);

                if (!canTraverse(grid, nRow, nCol)) continue;
                if (visitedPos.contains(next)) continue;

                visitedPos.add(next);

                if (grid.get(nRow).get(nCol) == 0) {
                    queue.add(List.of(nRow, nCol, dist + 1));
                } else { // house: count the distance, but do not traverse through it
                    visitedHouses++;
                    totalDist += dist + 1;
                }
            }
        }

        return visitedHouses == houseCount ? totalDist : -1;
    }

    private static boolean canTraverse(List<List<Integer>> grid, int row, int col) {
        if (row < 0 || col < 0 || row >= grid.size() ||
                col >= grid.get(row).size()) return false;
        return grid.get(row).get(col) != 2;
    }
}
```

**Why `dist + 1`?** The current empty cell is `dist` steps from the candidate location. Reaching any adjacent house takes **one more step**. Add that distance only when discovering a new house; for an empty neighbour, enqueue it with `dist + 1`.

**Complexity** (r = rows, c = columns, e = empty cells):
- **Time:** `O(rc + e × rc)`: one BFS per empty cell, each scanning at most the whole grid. Worst case `O((r × c)²)`.
- **Auxiliary space:** `O(r × c)`: visited set, queue and list of empty positions.

### Solution 2 — Independent BFS from each house (preferred when houses are fewer)

Reverse the traversal: distances are symmetric. Each house contributes its shortest distance to every reachable empty cell.

- `totalDist`: accumulated distance at each empty cell.
- `reachCount`: number of houses that reached each empty cell.
- Use a fresh visited set for each BFS, and reuse the two ArrayList-backed matrices.
- After all BFS calls, choose the empty cell with minimum total distance whose reach count equals the number of houses.

```java
import java.util.*;

class Source {
    public static int bestHouseBuild(List<List<Integer>> grid) {
        if (grid.isEmpty()) return -1;
        int rows = grid.size();
        int cols = grid.get(0).size();

        List<List<Integer>> totalDist = createMatrix(rows, cols);
        List<List<Integer>> reachCount = createMatrix(rows, cols);
        int houseCount = 0;

        for (int i = 0; i < rows; i++) {
            for (int j = 0; j < cols; j++) {
                if (grid.get(i).get(j) == 1) {
                    houseCount++;
                    bfs(grid, i, j, totalDist, reachCount);
                }
            }
        }

        int minDist = Integer.MAX_VALUE;
        for (int i = 0; i < rows; i++) {
            for (int j = 0; j < cols; j++) {
                if (grid.get(i).get(j) == 0 &&
                    reachCount.get(i).get(j) == houseCount) {
                    minDist = Math.min(minDist, totalDist.get(i).get(j));
                }
            }
        }
        return minDist == Integer.MAX_VALUE ? -1 : minDist;
    }

    private static void bfs(List<List<Integer>> grid, int row, int col,
                            List<List<Integer>> totalDist,
                            List<List<Integer>> reachCount) {
        Set<List<Integer>> visited = new HashSet<>();
        Queue<List<Integer>> qu = new ArrayDeque<>();
        qu.add(List.of(row, col, 0));
        visited.add(List.of(row, col));

        List<List<Integer>> dirs = List.of(
            List.of(1, 0), List.of(-1, 0),
            List.of(0, 1), List.of(0, -1)
        );

        while (!qu.isEmpty()) {
            List<Integer> node = qu.remove();
            int iRow = node.get(0);
            int iCol = node.get(1);
            int dist = node.get(2);

            for (List<Integer> dir : dirs) {
                int nRow = iRow + dir.get(0);
                int nCol = iCol + dir.get(1);

                if (!canTraverse(grid, nRow, nCol)) continue;
                if (visited.contains(List.of(nRow, nCol))) continue;
                visited.add(List.of(nRow, nCol));

                totalDist.get(nRow).set(nCol,
                    totalDist.get(nRow).get(nCol) + dist + 1);
                reachCount.get(nRow).set(nCol,
                    reachCount.get(nRow).get(nCol) + 1);

                qu.add(List.of(nRow, nCol, dist + 1));
            }
        }
    }

    private static boolean canTraverse(List<List<Integer>> grid, int row, int col) {
        if (row < 0 || col < 0 || row >= grid.size() ||
            col >= grid.get(row).size()) return false;
        return grid.get(row).get(col) == 0;
    }

    private static List<List<Integer>> createMatrix(int rows, int cols) {
        List<List<Integer>> matrix = new ArrayList<>();
        for (int i = 0; i < rows; i++) {
            matrix.add(new ArrayList<>(Collections.nCopies(cols, 0)));
        }
        return matrix;
    }
}
```

**Complexity:** Time `O(rc + h × rc)`; auxiliary space `O(rc)`, where h is the number of houses. Each BFS has its own visited set, discarded before the next BFS.

<img width="243" height="169" alt="image" src="https://github.com/user-attachments/assets/b8263e4c-6b76-4889-b4b6-bfc4919e66f2" />. 
<img width="661" height="262" alt="image" src="https://github.com/user-attachments/assets/27461b46-ce73-4b44-8dd0-7974d93eb806" />. 
<img width="653" height="322" alt="image" src="https://github.com/user-attachments/assets/5a3b43ff-f472-4d45-9958-afbfb09fb33a" />. 

### Solution 3 — Simultaneous BFS with source tracking(Structy)

Enqueue all houses initially. Each queue entry stores both the current position and distance, and the source house. For each cell, maintain a set of source houses that have reached it. Each (cell, source) pair is visited at most once.

Unlike ordinary multi-source BFS (which finds the nearest source), this retains separate shortest distances from every source.

```java
import java.util.List;
import java.util.HashMap;
import java.util.HashSet;
import java.util.ArrayDeque;

class Source {
    public static int bestHouseBuild(List<List<Integer>> grid) {
        ArrayDeque<List<List<Integer>>> queue = new ArrayDeque<>();
        HashMap<List<Integer>, Integer> totalDistance = new HashMap<>();
        HashMap<List<Integer>, HashSet<List<Integer>>> visited = new HashMap<>();

        for (int r = 0; r < grid.size(); r++) {
            for (int c = 0; c < grid.get(0).size(); c++) {
                List<Integer> pos = List.of(r, c);
                totalDistance.put(pos, 0);
                visited.put(pos, new HashSet<>());
                if (grid.get(r).get(c) == 1) {
                    queue.add(List.of(List.of(r, c, 0), pos));
                    visited.get(pos).add(pos);
                }
            }
        }

        int numHouses = queue.size();
        List<List<Integer>> deltas = List.of(
            List.of(1, 0), List.of(-1, 0),
            List.of(0, 1), List.of(0, -1)
        );

        while (!queue.isEmpty()) {
            List<List<Integer>> entry = queue.remove();
            List<Integer> current = entry.get(0);
            List<Integer> src = entry.get(1);
            int r = current.get(0);
            int c = current.get(1);
            int dist = current.get(2);

            for (List<Integer> delta : deltas) {
                int newRow = r + delta.get(0);
                int newCol = c + delta.get(1);
                List<Integer> newPos = List.of(newRow, newCol);

                boolean rowInbounds = 0 <= newRow && newRow < grid.size();
                boolean colInbounds = 0 <= newCol && newCol < grid.get(0).size();

                if (rowInbounds && colInbounds &&
                    grid.get(newRow).get(newCol) == 0 &&
                    !visited.get(newPos).contains(src)) {

                    visited.get(newPos).add(src);
                    queue.add(List.of(List.of(newRow, newCol, dist + 1), src));
                    totalDistance.put(newPos, totalDistance.get(newPos) + dist + 1);
                }
            }
        }

        int minDistance = -1;
        for (int r = 0; r < grid.size(); r++) {
            for (int c = 0; c < grid.get(0).size(); c++) {
                List<Integer> pos = List.of(r, c);
                if (grid.get(r).get(c) == 0 &&
                    visited.get(pos).size() == numHouses &&
                    (minDistance == -1 || totalDistance.get(pos) < minDistance)) {
                    minDistance = totalDistance.get(pos);
                }
            }
        }
        return minDistance;
    }
}
```

**Complexity:** Time `O(rc + h × rc)`; auxiliary space `O(rc + h × rc)`. Unlike solution 2, the visited map retains all source-to-cell associations simultaneously.

### Interview comparison

r = rows, c = columns, e = empty cells, h = houses.

| Approach | Time | Auxiliary space |
|---|---|---|
| BFS from each empty cell | O(rc + e × rc) | O(rc) |
| Independent BFS from each house | O(rc + h × rc) | O(rc) |
| Simultaneous BFS with source tracking | O(rc + h × rc) | O(rc + h × rc) |

- All three have quadratic worst-case time in the number of grid cells.
- Prefer solution 2 when houses are fewer than empty cells; solution 1 when the reverse is true.
- Solution 3 has no asymptotic time advantage over solution 2 and uses more memory.
- An adaptive approach can select solution 1 or 2 based on the counts, with time O(rc × (1 + min(e, h))) and space O(rc).
- Solutions 2 and 3 assume a rectangular grid; all complexities assume constant-time indexed grid access and expected constant-time hash operations.

---

## 12. breaking boundaries

<img width="735" height="601" alt="image" src="https://github.com/user-attachments/assets/f281e17b-994d-45c5-8881-2a19a4403fc3" />

---
### Approach
<img width="735" height="650" alt="Approach diagram 1" src="https://github.com/user-attachments/assets/b2fa25cb-ab6c-48b8-8460-dfabfacd826c" />

<img width="735" height="650" alt="Approach diagram 2" src="https://github.com/user-attachments/assets/e161e6b2-eb12-4195-b17b-ce83237f34b3" />

<img width="735" height="650" alt="Approach diagram 3" src="https://github.com/user-attachments/assets/fe019352-b603-4120-827b-4139ac61123a" />

<img width="735" height="650" alt="Approach diagram 4" src="https://github.com/user-attachments/assets/9e3897a8-0c8d-4cc6-876d-28393a011b69" />
---
### Final Solution
<img width="569" height="403" alt="image" src="https://github.com/user-attachments/assets/a10bd5a2-c510-470a-a849-b813fc51283a" />

---

## 13. Token Replace

**Problem:** Replace every token enclosed in `$` with its value from a map. Tokens are consumed **left to right**, and the input is well-formed. Replacement values are treated as plain text (no recursive expansion).

**Example:**

```java
Map<String, String> tokens = new HashMap<>();
tokens.put("$LOCATION$", "park");
tokens.put("$ANIMAL$", "dog");

tokenReplace("Walk the $ANIMAL$ in the $LOCATION$!", tokens);
// -> "Walk the dog in the park!"

tokens.put("$first$", "alpha");
tokens.put("$second$", "beta");
tokens.put("$third$", "gamma");

tokenReplace("$first$second$third$", tokens);
// -> "alphasecondgamma"
```

### Approach — Two pointers

- Scan the input from left to right using index `i`.
- For an ordinary character, append it directly to the result.
- At `$`, find the next `$` using index `j`; the whole token is `substring(i, j + 1)`.
- Append the mapped replacement and resume scanning from `j + 1`.
- Adjacent dollar signs may belong to different tokens; always consume a token before moving on.
- Java reminder: `substring(start, end)` includes `start` but **excludes** `end`.

<img width="433" height="299" alt="image" src="https://github.com/user-attachments/assets/b3e49baa-5183-4a1b-b8fe-a9b85ce6d8cc" />

### solution

```java
import java.util.*;

class Source {
    public static String tokenReplace(String s, Map<String, String> tokens) {
        StringBuilder result = new StringBuilder();
        int i = 0;

        while (i < s.length()) {
            if (s.charAt(i) == '$') {
                int j = i + 1;
                while (s.charAt(j) != '$') {
                    j++;
                }

                String key = s.substring(i, j + 1);
                result.append(tokens.get(key));
                i = j + 1;
            } else {
                result.append(s.charAt(i));
                i++;
            }
        }

        return result.toString();
    }
}
```

**Complexity:** `n` = input length; `m` = output length; `t` = maximum token length. Time `O(n + m)` and auxiliary space `O(t)` for token extraction (excluding the `O(m)` output). Assumes average `O(1)` map lookup.

---

## 14. Token Transform

**Problem:** Replace tokens with their **fully evaluated** values. A replacement value may reference other tokens, but there are no circular dependencies.

**Example:**

```java
Map<String, String> tokens = new HashMap<>();
tokens.put("$A$", "hello $B$");
tokens.put("$B$", "$C$");
tokens.put("$C$", "world");

tokenTransform("Say $A$!", tokens);
// -> "Say hello world!"
```

### Approach — Recursion + memoization

- Reuse the same two-pointer token parser from Token Replace.
- When a token appears, recursively transform its mapped value (which may contain further tokens).
- Store the **fully resolved** value in a memo map, keyed by the token (for example `"$A$"`).
- Reuse memoized results to avoid expanding the same dependency repeatedly.
- Resolve only tokens reachable from the input; leave the original `tokens` map unchanged.
- No cycle detection is necessary because circular dependencies are excluded.

<img width="394" height="376" alt="image" src="https://github.com/user-attachments/assets/f4fab12c-b368-40ee-b123-2399824209af" />

### solution

```java
import java.util.*;

class Source {
    public static String tokenTransform(String s, Map<String, String> tokens) {
        return transform(s, tokens, new HashMap<String, String>());
    }

    private static String transform(String s,
                                    Map<String, String> tokens,
                                    Map<String, String> memo) {
        StringBuilder result = new StringBuilder();
        int i = 0;

        while (i < s.length()) {
            if (s.charAt(i) == '$') {
                int j = i + 1;
                while (s.charAt(j) != '$') {
                    j++;
                }

                String key = s.substring(i, j + 1);

                if (!memo.containsKey(key)) {
                    String resolved = transform(tokens.get(key), tokens, memo);
                    memo.put(key, resolved);
                }

                result.append(memo.get(key));
                i = j + 1;
            } else {
                result.append(s.charAt(i));
                i++;
            }
        }

        return result.toString();
    }
}
```

**Complexity:** `n` = input length; `t` = total length of reachable token definitions; `e` = total length of all fully expanded reachable token values; `m` = final output length. Time `O(n + t + e + m)`; space `O(t + e + m)` including memoization, recursion and output. Expansion size can be much larger than the input.

**Interview takeaway:** Token Replace is a linear scan; Token Transform adds recursive dependency resolution and memoization.
