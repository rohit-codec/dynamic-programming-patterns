# [LeetCode 746 — Min Cost Climbing Stairs](https://leetcode.com/problems/min-cost-climbing-stairs/description/)

## 1. Problem Definition

You are given an integer array `cost[]`, where `cost[i]` represents the cost of stepping on stair `i`.

Rules:

1. You can start from index `0` or index `1`.
2. After paying the cost of a stair, you can climb either 1 or 2 steps.
3. You need to reach the top, which is index `n` (just beyond the last stair).
4. Return the minimum total cost to reach the top.

**Example 1:**

```cpp
cost = {10, 15, 20};
Output = 15;
```

**Example 2:**

```cpp
cost = {1,100,1,1,1,100,1,1,100,1};
Output = 6;
```

## 2. Approach, Intuition & Pattern

**Pattern: 1D DP — Minimization**

### How to think about this problem?

At every stair, we have two choices:

- Climb 1 step.
- Climb 2 steps.

We need to find the minimum cost to reach the top.

There are two ways to define the DP state.

**State 1: Cost to reach a stair**

```cpp
dp[i] = Minimum cost to reach stair i.
```

Transition:

\[
dp[i] = cost[i] + \min(dp[i-1],dp[i-2])
\]

Base cases:

```cpp
dp[0] = cost[0];
dp[1] = cost[1];
```

Final answer:

```cpp
min(dp[n-1], dp[n-2]);
```

**State 2: Minimum cost starting from a stair**

```cpp
solve(i) = Minimum cost to reach the top starting from index i.
```

Transition:

\[
solve(i)=cost[i]+\min(solve(i+1),solve(i+2))
\]

Base case:

```cpp
if(i >= n) return 0;
```

Final answer:

```cpp
min(solve(0), solve(1));
```

### DP Identification Clues

| Clue | Meaning |
|---|---|
| Minimum cost | Minimization DP |
| 1 or 2 steps | Multiple choices |
| Previous two positions | 1D DP |
| Repeated calculations | Overlapping subproblems |

## 3. Memoization (Top-Down)

**Approach:** Start from the original problem and recursively explore the two possible choices.

### Steps

1. If `i >= n`, return 0 because we have reached the top.
2. Check whether the result is already calculated.
3. Calculate the cost of taking one step or two steps.
4. Add the current stair cost.
5. Store and return the minimum result.

### C++ Code

```cpp
class Solution {
public:
    int solve(int i, vector<int>& cost, vector<int>& dp) {
        int n = cost.size();

        if(i >= n)
            return 0;

        if(dp[i] != -1)
            return dp[i];

        int one = solve(i + 1, cost, dp);
        int two = solve(i + 2, cost, dp);

        return dp[i] = cost[i] + min(one, two);
    }

    int minCostClimbingStairs(vector<int>& cost) {
        int n = cost.size();
        vector<int> dp(n, -1);

        return min(solve(0, cost, dp),
                   solve(1, cost, dp));
    }
};
```

### Complexity

- Time: O(n) — Each state is calculated once.
- Space: O(n) — DP array + recursion stack.

## 4. Tabulation (Bottom-Up)

**Approach:** Start from the base cases and calculate the answer iteratively.

### Steps

1. Create a DP array of size `n`.
2. Initialize the first two positions.
3. Run a loop from index 2.
4. Calculate the minimum cost using the previous two positions.
5. Return the minimum of the last two positions.

### C++ Code

```cpp
class Solution {
public:
    int minCostClimbingStairs(vector<int>& cost) {
        int n = cost.size();

        vector<int> dp(n);

        dp[0] = cost[0];
        dp[1] = cost[1];

        for(int i = 2; i < n; i++) {
            dp[i] = cost[i] +
                    min(dp[i-1], dp[i-2]);
        }

        return min(dp[n-1], dp[n-2]);
    }
};
```

### Dry Run

Input:

```cpp
cost = {10, 15, 20};
```

| i | cost[i] | dp[i-1] | dp[i-2] | dp[i] |
|---|---:|---:|---:|---:|
| 0 | 10 | - | - | 10 |
| 1 | 15 | - | - | 15 |
| 2 | 20 | 15 | 10 | 30 |

Final answer:

```cpp
min(dp[2], dp[1])
= min(30, 15)
= 15
```

**Output: 15**

### Complexity

- Time: O(n)
- Space: O(n) — DP array.

## 5. Space Optimization

<mark>Optimal Approach</mark>

**Observation:**

We only need the previous two DP states to calculate the current state.

Instead of storing the entire DP array, maintain two variables:

```cpp
prev2 = dp[i-2];
prev1 = dp[i-1];
```

### Steps

1. Initialize `prev2 = cost[0]`.
2. Initialize `prev1 = cost[1]`.
3. Calculate the current minimum cost.
4. Update the previous variables.
5. Return the minimum of the last two values.

### C++ Code

```cpp
class Solution {
public:
    int minCostClimbingStairs(vector<int>& cost) {
        int n = cost.size();

        int prev2 = cost[0];
        int prev1 = cost[1];

        for(int i = 2; i < n; i++) {
            int curr = cost[i] + min(prev1, prev2);

            prev2 = prev1;
            prev1 = curr;
        }

        return min(prev1, prev2);
    }
};
```

### Dry Run

Input:

```cpp
cost = {10, 15, 20};
```

Initial:

```cpp
prev2 = 10;
prev1 = 15;
```

At `i = 2`:

```cpp
curr = 20 + min(15, 10);
     = 30;
```

Update:

```cpp
prev2 = 15;
prev1 = 30;
```

Return:

```cpp
min(prev1, prev2) = 15;
```

### Complexity

- Time: O(n)
- Space: O(1)

## 6. Comparison of All Approaches

| Approach | Time | Auxiliary Space |
|---|---|---|
| Memoization | O(n) | O(n) |
| Tabulation | O(n) | O(n) |
| Space Optimization | O(n) | O(1) |

**Best Approach:** Space Optimization.

## 7. Important Lines to Remember

**1. Memoization transition**

```cpp
return dp[i] = cost[i] + min(one, two);
```

**2. Tabulation transition**

```cpp
dp[i] = cost[i] + min(dp[i-1], dp[i-2]);
```

**3. Final answer**

```cpp
return min(dp[n-1], dp[n-2]);
```

**4. Space optimization**

```cpp
int curr = cost[i] + min(prev1, prev2);

prev2 = prev1;
prev1 = curr;
```

| Property | Details |
|---|---|
| Difficulty | Easy |
| Pattern | 1D DP |
| DP Type | Minimization DP |
| Approach | Memoization, Tabulation, Space Optimization |
| Time Complexity | O(n) |
| Optimal Space | O(1) |

### Important Trick

Whenever a DP state depends only on the previous two states, consider replacing the DP array with two variables.

## 8. Similar DSA / LeetCode Problems

| LC No. | Problem | Difficulty | Pattern |
|---|---|---|---|
| 70 | Climbing Stairs | Easy | 1D DP |
| 198 | House Robber | Medium | Take / Skip DP |
| 213 | House Robber II | Medium | Circular 1D DP |
| 64 | Minimum Path Sum | Medium | Grid Minimization DP |
| 120 | Triangle | Medium | Triangle DP |
| 983 | Minimum Cost For Tickets | Medium | 1D Minimization DP |

### Learning Connection

- **LC 70:** Count the number of ways using previous states.
- **LC 746:** Find the minimum cost using previous states.
- **LC 198:** Choose between taking and skipping the current element.

These problems share the concept of building a solution using smaller subproblems.

## 9. Quick Revision

| Concept | Remember |
|---|---|
| Problem | Min Cost Climbing Stairs |
| LC Number | 746 |
| Pattern | 1D DP |
| DP Type | Minimization |
| State | Minimum cost to reach stair i |
| Transition | `cost[i] + min(dp[i-1], dp[i-2])` |
| Base Cases | `dp[0] = cost[0]`, `dp[1] = cost[1]` |
| Answer | `min(dp[n-1], dp[n-2])` |
| Optimization | Previous two states |
| Optimal TC | O(n) |
| Optimal SC | O(1) |

**Key Learning:** DP state + transition + base cases are the three most important things to identify before implementing any DP problem.