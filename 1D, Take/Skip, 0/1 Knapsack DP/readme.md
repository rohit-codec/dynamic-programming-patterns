# 1D Dynamic Programming (DP)

## 1. Introduction

**1D Dynamic Programming** is a technique in which we store the results of subproblems in a one-dimensional array to avoid repeated calculations.

```cpp
vector<int> dp(n);
```

Here:
- `dp[i]` represents the answer to a subproblem at index `i`.
- The current state depends on one or more previous states.
- Previously calculated results are reused.

### Why Use 1D DP?

- Avoid repeated recursive calculations.
- Optimize brute-force solutions.
- Solve minimum, maximum and counting problems.
- Reduce time complexity using memoization and tabulation.

---

## 2. When to Identify 1D DP?

Look for these clues in problem statements:

| Clue | Possible DP Pattern |
|---|---|
| Previous elements or positions | 1D DP |
| Minimum or maximum cost | Min/Max DP |
| Number of ways | Counting DP |
| Consecutive elements | 1D DP |
| One-step or two-step movement | Previous State DP |
| Choose or reject an element | Take / Skip DP |
| Maximum sum of selected elements | Take / Skip DP |
| Subsequence or subarray | 1D DP / Other DP patterns |

---

## 3. Types of 1D DP

| Pattern | Concept |
|---|---|
| Previous State DP | Current state depends on previous states. |
| Take / Skip DP | Choose or reject the current element. |
| Minimum DP | Find the minimum possible cost. |
| Maximum DP | Find the maximum possible value. |
| Counting DP | Count the number of valid ways. |
| Boolean DP | Determine whether a condition is possible. |
| Subsequence DP | Find the best subsequence satisfying conditions. |

---

## 4. Basic 1D DP Structure

### DP State

```cpp
dp[i] = Answer for subproblem at index i;
```

### General Transition

```cpp
dp[i] = f(dp[i-1], dp[i-2], ...);
```

### General Workflow

```text
             Problem
                |
                v
             DP State
                |
                v
              Choices
                |
                v
            Transition
                |
                v
             Base Case
                |
                v
       Memoization / Tabulation
                |
                v
        Space Optimization
```

---

# 5. Take / Skip DP Pattern

## Concept

Take / Skip is a DP pattern where at every index we have two choices:

1. **Take:** Select the current element.
2. **Skip:** Ignore the current element.

We calculate the results of both choices and combine them according to the problem's objective.

### Decision Structure

```text
             Current Element
                    |
              +-----+-----+
              |           |
             TAKE        SKIP
              |           |
        Select Element  Ignore Element
              |           |
         Previous State  Previous State
              |           |
              +-----+-----+
                    |
             Combine Results
```

## When to Use Take / Skip?

Look for these conditions:

- You can select or reject an element.
- Selecting an element restricts other selections.
- Adjacent elements cannot be selected together.
- You need maximum profit, sum or value.
- You need to count valid subsets.
- You need to determine whether a target can be formed.

## Identification Clues

| Problem Clue | Think About |
|---|---|
| Choose or reject an element | Take / Skip |
| Cannot select adjacent elements | Take / Skip |
| Maximum sum without adjacent elements | Take / Skip |
| Include or exclude an element | Take / Skip |
| Select items within a capacity | Knapsack DP |
| Maximize profit with selection restrictions | Take / Skip |

---

## 6. Take / Skip — General Recurrence

For a maximization problem:

```cpp
int take = value[i] + solve(previous_valid_state);

int skip = solve(skip_state);

return max(take, skip);
```

For minimization:

```cpp
return min(take, skip);
```

For counting:

```cpp
return take + skip;
```

For Boolean decision:

```cpp
return take || skip;
```

**Important:** The previous state depends on the problem constraints.

For example, if adjacent elements cannot be selected:

```cpp
take = nums[i] + dp[i-2];
skip = dp[i-1];

dp[i] = max(take, skip);
```

If there is no adjacency restriction, the TAKE transition may use a different previous state.

---

## 7. Approaches Used in 1D DP

### A. Memoization (Top-Down)

- Uses recursion.
- Solves the original problem by breaking it into smaller subproblems.
- Stores calculated answers in a DP array.
- Avoids repeated recursive calls.

```cpp
if(dp[i] != -1)
    return dp[i];

return dp[i] = answer;
```

**Complexity:** Usually O(n) time and O(n) auxiliary space for linear-state DP, excluding any additional state dimensions.

### B. Tabulation (Bottom-Up)

- Uses iteration instead of recursion.
- Starts from base cases.
- Calculates answers in a suitable order.
- Stores results in a DP array.

```cpp
vector<int> dp(n);

dp[0] = base_case;

for(int i = 1; i < n; i++) {
    dp[i] = transition;
}
```

**Complexity:** Usually O(n) time and O(n) auxiliary space for linear-state DP.

### C. Space Optimization

- Observes which previous DP states are actually required.
- Removes the full DP array when possible.
- Uses a few variables instead.

```cpp
int prev2 = ...;
int prev1 = ...;

for(int i = 2; i < n; i++) {
    int curr = ...;

    prev2 = prev1;
    prev1 = curr;
}
```

**Complexity:** Often O(n) time and O(1) auxiliary space when only a fixed number of previous states are needed.

---

## 8. Important DP Concepts to Remember

| Term | Meaning |
|---|---|
| State | What does `dp[i]` represent? |
| Transition | How do we calculate the current state? |
| Base Case | Initial known answers. |
| Memoization | Recursion + DP storage. |
| Tabulation | Iteration + DP array. |
| Space Optimization | Reduce DP storage. |
| Overlapping Subproblems | Same subproblems are calculated repeatedly. |
| Optimal Substructure | Optimal answer can be built from optimal subproblem answers. |

---

## 9. Common Mistakes

1. Not defining the DP state clearly.
2. Writing the recurrence without understanding the choices.
3. Incorrect base cases.
4. Using the wrong previous index in TAKE.
5. Forgetting boundary conditions.
6. Updating previous variables in the wrong order.
7. Applying space optimization without checking dependencies.
8. Confusing minimum, maximum and counting transitions.

---

## 10. How to Approach Any 1D DP Problem

Follow this order:

1. Identify whether the problem has overlapping subproblems.
2. Define the DP state (`dp[i]`).
3. Identify the available choices.
4. Write the recurrence relation.
5. Determine the base cases.
6. Implement memoization.
7. Convert memoization into tabulation.
8. Check whether space optimization is possible.
9. Analyze time and auxiliary space complexity.

---

## 11. Pattern Recognition Cheat Sheet

| Requirement | Pattern / Operation |
|---|---|
| Count possible ways | Counting DP (`+`) |
| Find minimum cost | Minimization DP (`min`) |
| Find maximum value | Maximization DP (`max`) |
| Select or reject elements | Take / Skip |
| Cannot take adjacent elements | Take / Skip |
| Previous two states | Two-variable optimization |
| Find the best subsequence | Subsequence DP |
| Select items with capacity restrictions | Knapsack DP |

---

## 12. Golden Rules

1. Always define what `dp[i]` represents.
2. Identify choices before writing code.
3. Understand why a particular previous state is used.
4. Write the recurrence before implementation.
5. Handle base cases and boundaries carefully.
6. Learn memoization and tabulation before optimization.
7. Optimize space only when previous states are sufficient.
8. Never memorize transitions without understanding their logic.

### Quick Revision

```text
1D DP
 |
 +-- Previous State DP
 |
 +-- Take / Skip DP
 |
 +-- Minimum / Maximum DP
 |
 +-- Counting DP
 |
 +-- Boolean DP
 |
 +-- Subsequence DP
```

**Remember:**

`1D DP = State + Previous States + Transition`

`Take / Skip = Include + Exclude + Combine Results`

`DP Optimization = Reduce Repeated Work + Reduce Space`
