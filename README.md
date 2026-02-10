# Branch-and-Bound-
## Assignment Problem 
# Aim: 
To solve the Assignment Problem using the Branch and Bound technique and find the minimum 
cost assignment of tasks to persons. 
# Algorithm: 
1. Represent the cost matrix (persons × tasks). 
2. Reduce each row by subtracting the smallest value in that row. 
3. Reduce each column by subtracting the smallest value in that column. 
4. Start exploring assignments row by row. 
5. For each partial assignment, compute a lower bound: 
○ Current cost + remaining minimal values 
6. Put each partial assignment node into a priority queue (sorted by least cost). 
7. Expand the node with the lowest cost (best bound). 
8. Continue branching and updating bounds until: 
○ A complete assignment is formed. 
9. Output the assignment with minimum total cost. 
# Program: 
```C
#include <stdio.h> 
#define N 3 
int cost[N][N] = { 
{9, 2, 7}, 
{6, 4, 3}, 
{5, 8, 1} 
}; 
int assigned[N], bestCost = 9999; 
int bestAssign[N]; 
void solve(int person, int currentCost) { 
if (person == N) { 
if (currentCost < bestCost) { 
bestCost = currentCost; 
for (int i = 0; i < N; i++) 
bestAssign[i] = assigned[i]; 
} 
return; 
} 
if (currentCost >= bestCost) 
return;  // Bound pruning 
for (int task = 0; task < N; task++) { 
int used = 0; 
for (int k = 0; k < person; k++) 
if (assigned[k] == task) used = 1; 
if (!used) { 
assigned[person] = task; 
solve(person + 1, currentCost + cost[person][task]); 
} 
} 
} 
int main() { 
solve(0, 0); 
printf("Minimum Cost: %d\n", bestCost); 
printf("Assignments:\n"); 
for (int i = 0; i < N; i++) 
printf("Person %d -> Task %d\n", i, bestAssign[i]); 
return 0; 
}
```
# Output: 
```
Minimum Cost: 9 
Person 0 -> Task 1 
Person 1 -> Task 0 
Person 2 -> Task 2
```
# Result: 
Thus the Program Assignment Problem was executed successfully.
