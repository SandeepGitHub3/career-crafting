<h1>Problems</h1>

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


```mermaid
flowchart TD
    A["A · height 3"] --> B["B · height 2"]
    A --> C["C · height 1"]
    B --> D["D · height 0"]
    B --> E["E · height 1"]
    E --> G["G · height 0"]
    C --> F["F · height 0"]
    classDef layer0 fill:#b9f3df,color:#064e3b,stroke:#10b981
    classDef layer1 fill:#cde4ff,color:#1e3a8a,stroke:#3b82f6
    classDef layer2 fill:#e9d5ff,color:#581c87,stroke:#a855f7
    classDef layer3 fill:#fde68a,color:#713f12,stroke:#f59e0b
    class D,G,F layer0
    class E,C layer1
    class B layer2
    class A layer3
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

**Problem:** On an `n x n` chessboard, count the unique sequences of positions that take a knight from `(kr, kc)` to `(pr, pc)` in **exactly `m` moves**. The knight may revisit squares but cannot leave the board. Coordinates are 0-indexed.

- `n`: board size
- `m`: required number of moves
- `kr, kc`: starting row and column
- `pr, pc`: target row and column

[Knight's eight possible moves](https://structy-static.s3.amazonaws.com/knight-movement.png)

### Approach — DFS + Memoization

- From each square, try all **8 L-shaped moves**.
- Invalid (out-of-bounds) positions contribute `0` ways.
- When `m == 0`, contribute `1` only if the current square is the target; otherwise `0`.
- Memoize by **(row, column, moves remaining)**, since different paths can reach the same subproblem.
- Sum the ways from all eight moves. Revisiting a square is allowed.

### Java Solution

```java
import java.util.*;

class Source {
    private static final int[][] MOVES = {
        {-2, -1}, {-2, 1},
        {-1, -2}, {-1, 2},
        {1, -2},  {1, 2},
        {2, -1},  {2, 1}
    };

    public static int knightlyNumber(int n, int m, int kr, int kc,
                                    int pr, int pc) {
        return dfs(n, m, kr, kc, pr, pc, new HashMap<>());
    }

    private static int dfs(int n, int m, int r, int c,
                           int pr, int pc, Map<String, Integer> memo) {
        if (r < 0 || r >= n || c < 0 || c >= n) return 0;

        if (m == 0) {
            return (r == pr && c == pc) ? 1 : 0;
        }

        String key = r + "--" + c + "--" + m;
        if (memo.containsKey(key)) return memo.get(key);

        int ways = 0;
        for (int[] move : MOVES) {
            ways += dfs(n, m - 1, r + move[0], c + move[1],
                        pr, pc, memo);
        }

        memo.put(key, ways);
        return ways;
    }
}
```

**Complexity:**
- **Time:** `O(n² × m)` — up to `n² × m` states, each exploring 8 moves.
- **Space:** `O(n² × m)` memoization + `O(m)` recursion stack.

**Note:** The number of valid paths can exceed `int` range for large inputs; use `long` or `BigInteger` if necessary.

---

<h3>1. knapsack</h3>

- Problem Statement 
<img width="734" height="268" alt="image" src="https://github.com/user-attachments/assets/f22487dd-aa0b-47fb-8a28-608e56c14b0d" />

  
- Approach - Recursive decision tress with Bases cases
<img width="649" height="329" alt="image" src="https://github.com/user-attachments/assets/525400d6-ebfb-4f34-b06a-931834df5b96" />

- Time and Space Complexity
<img width="674" height="390" alt="image" src="https://github.com/user-attachments/assets/fb59603c-211a-4c06-a671-976d6351bf59" />

- Solution
```
class Source {
  public static double knapsack(List<Integer> values, List<Integer> weights, int weightLimit, int i, HashMap<List<Integer>, Double> memo) {
    if (weightLimit < 0) {
      return Double.NEGATIVE_INFINITY;
    }

    if (i == values.size()) {
      return 0;
    }

    List<Integer> key = List.of(weightLimit, i);
    if (memo.containsKey(key)) {
      return memo.get(key);
    }
    
    Double result = Math.max(
      values.get(i) + knapsack(values, weights, weightLimit - weights.get(i), i + 1, memo),
      knapsack(values, weights, weightLimit, i + 1, memo)
    );
    memo.put(key, result);
    return result;
  }
  
  public static int knapsack(List<Integer> values, List<Integer> weights, int weightLimit) {
    return (int) knapsack(values, weights, weightLimit, 0, new HashMap<>());
  }
}


- n = number of items 
- w = weight limit
- Time: O(nw)
- Space: O(nw)
```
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
## 13. breaking boundaries

<img width="735" height="601" alt="image" src="https://github.com/user-attachments/assets/f281e17b-994d-45c5-8881-2a19a4403fc3" />

---
### Approach
<img src="https://github.com/user-attachments/assets/b2fa25cb-ab6c-48b8-8460-dfabfacd826c" /><br>
<img src="https://github.com/user-attachments/assets/e161e6b2-eb12-4195-b17b-ce83237f34b3" /><br>
<img src="https://github.com/user-attachments/assets/fe019352-b603-4120-827b-4139ac61123a" /><br>
<img src="https://github.com/user-attachments/assets/9e3897a8-0c8d-4cc6-876d-28393a011b69" />
---
### Final Solution
<img width="569" height="403" alt="image" src="https://github.com/user-attachments/assets/a10bd5a2-c510-470a-a849-b813fc51283a" />


 
