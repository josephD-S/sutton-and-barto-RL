# sutton-and-barto-RL

My notes and code from working through *[Reinforcement Learning: An Introduction](http://incompleteideas.net/book/the-book-2nd.html)* (2nd edition) by Richard S. Sutton and Andrew G. Barto.

Each chapter is a Jupyter notebook that mixes written notes with from-scratch implementations of the algorithms in that chapter, usually reproducing the book's examples and figures. Everything is written with NumPy rather than an RL library, because the aim is to understand how each method works.

## Contents

### Chapter notebooks ([chapters/](chapters/))

| Notebook | Topic | What's inside |
|---|---|---|
| [chapter-1](chapters/chapter-1.ipynb) | Introduction | Core definitions: reward hypothesis, state and observability, policies, value functions, models, and the main types of agent |
| [chapter-2](chapters/chapter-2.ipynb) | Bandits & MDP foundations | Markov processes, reward processes and MDPs, Bellman equations; k-armed bandits, action-value methods, nonstationary problems, optimistic initial values |
| [chapter-3](chapters/chapter-3.ipynb) | Finite MDPs | Agent–environment interface, returns and episodes, policies and value functions, optimality |
| [chapter-4](chapters/chapter-4.ipynb) | Dynamic Programming | Iterative policy evaluation on Gridworld, policy iteration, value iteration, Exercises 4.5 and 4.7 |
| [chapter-5](chapters/chapter-5.ipynb) | Monte Carlo Methods | MC prediction and control, exploring starts, off-policy importance sampling, discounting-aware and per-decision importance sampling |
| [chapter-6](chapters/chapter-6.ipynb) | Temporal-Difference Learning | TD(0), batch updating, Sarsa, Q-learning, Expected Sarsa, Double Q-learning |
| [chapter-7](chapters/chapter-7.ipynb) | n-step Bootstrapping | n-step TD and Sarsa, off-policy n-step methods, control variates, tree backup, Q(σ) |
| [chapter-8](chapters/chapter-8.ipynb) | Planning and Learning | Dyna, changing environments, prioritised sweeping, expected vs. sample updates, trajectory sampling |
| [chapter-9](chapters/chapter-9.ipynb) | On-policy Prediction with Approximation | 1000-state random walk: gradient MC, semi-gradient TD(0), Fourier features, TD fixed point, a small neural network |
| [chapter-10](chapters/chapter-10.ipynb) | On-policy Control with Approximation | Mountain Car, average-reward n-step Sarsa |
| [chapter-11](chapters/chapter-11.ipynb) | Off-policy Methods with Approximation | Baird's counterexample |
| [chapter-12](chapters/chapter-12.ipynb) | Eligibility Traces | TD(λ) on the 19-state random walk |

### Projects

- **[racetrack.ipynb](racetrack.ipynb)**: the racetrack problem from the Monte Carlo chapter (Exercise 5.12), solved with off-policy Monte Carlo control.
- **[revisiting-tm/](revisiting-tm/)**: *Ice Skating*, a custom gridworld I designed to revisit the tabular methods. The floor is ice, so the agent controls its velocity rather than its position and has to avoid holes and walls to reach the goal. It compares one-step and n-step Q-learning, importance sampling, n-step tree backup and Dyna-Q, with animations of the learned behaviour.

## Running the notebooks

The notebooks need Python 3 and:

```bash
pip install numpy matplotlib seaborn tqdm jupyter
```

Then run `jupyter notebook` (or open the notebooks in VS Code).

## Progress

Chapters 1–8 (tabular methods) are complete. I'm currently working through Part II (approximate solution methods), so chapters 9–12 are still in progress.
