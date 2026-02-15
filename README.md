# MCTS-Gridworld: Discrete Planning with Monte Carlo Tree Search

This project implements a **Monte Carlo Tree Search (MCTS)** algorithm to solve a discrete deterministic environment. Unlike reinforcement learning methods that learn a policy offline (like Q-Learning), this agent uses online planning to determine the optimal move at each step by building a search tree in real-time.

The goal is to navigate a $4 \times 4$ Gridworld from a starting state to a goal state using the UCB (Upper Confidence Bound) formula to balance exploration and exploitation.

## Environment: 4x4 Gridworld

*   **Grid Size:** $4 \times 4$
*   **Start State:** $(0, 0)$
*   **Goal State:** $(3, 3)$
*   **Rewards:** $+1$ for reaching the goal, $0$ otherwise.
*   **Actions:** Up, Down, Left, Right.
*   **Termination:** Reaching the goal state.

## Algorithm Implementation

The MCTS agent executes the following four phases for every decision step:

1.  **Selection:** The algorithm traverses the current tree from the root to a leaf node using the **UCB1** formula:
    $$ \text{UCB}(s, a) = Q(s, a) + c \sqrt{\frac{\ln N(s)}{N(s, a)}} $$
    where $c$ is the exploration constant.

2.  **Expansion:** If the selected node represents a non-terminal state and has unvisited children, a new child node is added to the tree.

3.  **Simulation (Rollout):** From the new node, the agent performs a random rollout (random policy) until it reaches a terminal state or a step limit.

4.  **Backpropagation:** The result of the simulation (Reward: 1 or 0) is propagated back up the tree, updating the visit counts ($N$) and value sums ($Q$) for all nodes along the path.

### Running the Simulation
To run the agent and see the step-by-step decision process:

```bash
python mcts_gridworld.py
```

### Configuration
You can modify the following hyperparameters in the `run_episode` function:
*   `num_simulations`: The number of MCTS iterations per move (e.g., 100, 1000).
*   `exploration_const` ($c$): Controls the balance between visiting new nodes vs. high-value nodes (default $\approx 1.414$).

## Results

### Execution Trace
Below is an example trace of the agent finding the goal.

**Parameters:** `Simulations=100`, `c=1.414`

```text
Step 1: At (0, 0) -> Action Left -> New State (0, 0)
Step 2: At (0, 0) -> Action Up -> New State (0, 0)
Step 3: At (0, 0) -> Action Right -> New State (0, 1)
Step 4: At (0, 1) -> Action Right -> New State (0, 2)
Step 5: At (0, 2) -> Action Left -> New State (0, 1)
Step 6: At (0, 1) -> Action Left -> New State (0, 0)
Step 7: At (0, 0) -> Action Right -> New State (0, 1)
Step 8: At (0, 1) -> Action Right -> New State (0, 2)
Step 9: At (0, 2) -> Action Down -> New State (1, 2)
Step 10: At (1, 2) -> Action Down -> New State (2, 2)
Step 11: At (2, 2) -> Action Right -> New State (2, 3)
Step 12: At (2, 3) -> Action Down -> New State (3, 3)
Goal Reached!
```