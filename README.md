# Aging Water Mains and the Firefighting Trap

**A system dynamics model of pipe renewal, breaks, leakage and budget, built in Vensim® PLE and reproduced in Python**

Roozbeh Ghasemi, PhD

This repository is a complete system dynamics project for a water distribution network: problem definition, model building, policy analysis, sensitivity analysis and interpretation. All quantities are in US customary units (miles of main, million gallons, dollars).

## The question

A hypothetical water utility operates 600 miles of mains with a fixed budget of \$6 million per year. Break repairs and the cost of leaked water are paid first, and planned pipe renewal receives whatever is left. What happens to the network over 50 years, would a larger budget fix it, and how robust is the answer?

## The model

Pipe length is held in three condition classes (good, fair, poor) that form an aging chain. Two reinforcing loops, R1 and R2, describe the firefighting trap: more poor pipe means more reactive spending, less money for renewal and even more poor pipe.

![Stock and flow diagram with feedback loops](figures/model_diagram.png)

## Key results

| Result in 2076 | Baseline (\$6M per year) | Proactive (+\$8M per year from 2030) | Delayed (+\$8M per year from 2045) |
|---|---|---|---|
| Poor pipes (miles) | 348 | 8 | 119 |
| Breaks per year | 192 | 39 | 88 |
| Breaks per 100 miles per year | 32 | 6 | 15 |
| Real losses (% of water supplied) | 22.5 | 6.8 | 12.4 |
| Total cost of ownership (\$ million) | 722 | 668 | 691 |

- With a fixed budget, the money left for renewal is squeezed to zero in 2065.
- The sustaining budget is about \$12 million per year, roughly double the current budget.
- Each year of delay leaves about 7.4 miles more poor pipe in 2076.
- In a Monte Carlo analysis with 1,000 runs, the proactive strategy has the lower total cost of ownership in every run.

![Policy comparison](figures/fig2_policy.png)

## Contents

| File | What it contains |
|---|---|
| [Problem.md](Problem.md) | Problem narrative, definition of every variable, and the assignment in four parts |
| [Vensim-Guide.md](Vensim-Guide.md) | Step by step instructions for building the model in Vensim PLE |
| [Solution.md](Solution.md) | Results, graphs, sensitivity analysis and interpretation |
| [Water-Mains-Renewal-SD-Model.ipynb](Water-Mains-Renewal-SD-Model.ipynb) | The same model in Python, with every analysis reproduced step by step |
| `figures/` | Figures used in the documents; regenerated when the notebook runs |

## Methods

- Stock and flow modeling with Euler integration, identical equations and time step in Vensim and Python
- Causal loop analysis of reinforcing and balancing feedback
- Policy experiments with total cost of ownership, including the renewal backlog liability
- One-at-a-time sensitivity (tornado chart), parameter sweeps and Monte Carlo analysis with rank correlation

## Software

- Vensim® PLE Version 11.1.0, Build: TK-2026-11-20.561
- Python 3 with NumPy, pandas and Matplotlib

## Note on data

The utility is hypothetical. Parameter values are illustrative and were chosen so that the starting point is close to published North American benchmarks; see the references in [Solution.md](Solution.md).
