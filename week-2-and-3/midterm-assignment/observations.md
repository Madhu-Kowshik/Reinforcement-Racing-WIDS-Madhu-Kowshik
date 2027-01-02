# Problem 001 — Observations

**Name:**  
**Date:** 2 January 2027

## Evaluation results

| Metric | SARSA | Q-Learning |
|---|---:|---:|
|---|---:|---:|
| Success rate | 100.0% | 100.0% |
| Average steps on success | 8.00 | 8.00 |
| Shortest possible path | 8 | 8 |
| Average reward | 3.00 | 3.00 |
| Path efficiency | 100.0% | 100.0% |
| Performance score / 100 | 100.0 | 100.0 |

## Observations

1. Both SARSA and Q-Learning learned the task successfully, as each reached the goal in all 200 evaluation episodes.
2. Neither algorithm found a shorter path than the other: both averaged 8 steps, equal to the shortest possible path.
3. The learning curve shows that the moving-average reward improved rapidly during the early episodes and then stabilised as training progressed.
4. The plotted curves are close to each other; Q-Learning appears to improve slightly faster at some points, but this did not lead to a difference in final evaluation metrics.
5. The run used the supplied default training parameters; alpha, gamma and epsilon decay were not varied in a separate experiment.
6. Results across different random seeds were not tested, so consistency across seeds cannot be concluded from this run.
7. SARSA is on-policy because it updates using the next action selected by its current epsilon-greedy policy, whereas Q-Learning is off-policy because it uses the maximum next-state Q-value; SARSA can be useful when learning while accounting for exploratory behaviour, while Q-Learning directly targets a greedy policy.

## Screenshot

Add the learning-curve screenshot from your run here.
