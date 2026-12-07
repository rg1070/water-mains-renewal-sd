# Problem

**Aging Water Mains and the Firefighting Trap: a system dynamics model of pipe renewal**

Roozbeh Ghasemi, PhD

[Overview](README.md) | [Problem](Problem.md) | [Vensim Guide](Vensim-Guide.md) | [Solution](Solution.md) | [Python notebook](Water-Mains-Renewal-SD-Model.ipynb)

---

## The problem

A hypothetical mid-size water utility operates 600 miles of water mains and bills about 6,800 million gallons (MG) of water per year, an average of 18.6 million gallons per day. A condition assessment in 2026 classifies the network into three classes:

- **Good:** 300 miles of pipe with few breaks and little leakage.
- **Fair:** 210 miles of pipe that has started to deteriorate.
- **Poor:** 90 miles of pipe at the end of its service life, which breaks and leaks far more than the rest.

Pipes move in one direction as they age: from Good to Fair after about 40 years, and from Fair to Poor after about 30 more years. A pipe in poor condition stays in service until the utility renews it. A renewed pipe returns to the Good class, so the total length of the network stays at 600 miles.

**How the budget works.** The utility has a fixed budget of \$6 million per year for the distribution network. Three items are paid from it:

1. **Break repairs.** Every break must be repaired, at an average cost of \$15,000.
2. **The cost of lost water.** Every gallon that leaks has been treated and pumped, at a cost of \$2.00 per 1,000 gallons, which is \$2,000 per MG.
3. **Planned renewal.** Replacing one mile of main costs \$1.2 million.

The first two items are reactive and cannot be postponed. Renewal receives whatever money is left:

> *Renewal Budget = MAX(0, Total Budget − Reactive Spending)*

> *Renewal Rate = MIN(Renewal Budget / Unit Renewal Cost, Poor Pipes / Minimum Renewal Time)*

**Why this is a feedback problem.** More poor pipe means more breaks and more leakage, which means more reactive spending, which leaves less money for renewal, which leaves even more poor pipe. This reinforcing loop is known as the firefighting trap. The utility's board asks three questions:

1. What happens to the network over the next 50 years if the budget stays at \$6 million per year?
2. Would a budget increase of \$8 million per year fix the problem, and does it matter whether it starts in 2030 or in 2045?
3. How confident can we be in the answer, given that deterioration rates and costs are uncertain?

**Simplifying assumptions.** The network does not grow. Water demand is constant. All costs are in constant 2026 dollars with no discounting. Renewal is applied to poor pipe only. Breaks and leakage depend only on the condition class.

**Software.** The model is built in Vensim® PLE Version 11.1.0, Build: TK-2026-11-20.561. The companion Jupyter notebook reproduces it in Python.

## Variable definitions

The model has 5 stocks, 3 flows, 15 auxiliary variables and 16 constants. Use these exact names in Vensim.

### Stocks and flows

| Variable | Type | Definition | Value or equation | Units |
|--------|----|-----------|-----------|-----|
| Good Pipes | Stock | Length of mains in good condition | Starts at 300; filled by Renewal Rate, drained by Aging Good to Fair | mile |
| Fair Pipes | Stock | Length of mains in fair condition | Starts at 210; filled by Aging Good to Fair, drained by Aging Fair to Poor | mile |
| Poor Pipes | Stock | Length of mains in poor condition, due for renewal | Starts at 90; filled by Aging Fair to Poor, drained by Renewal Rate | mile |
| Cumulative Breaks | Stock | Breaks accumulated since 2026 | Starts at 0; accumulates Breaks per Year | Break |
| Cumulative Spending | Stock | Money spent since 2026 | Starts at 0; accumulates Total Spending | \$ |
| Aging Good to Fair | Flow | Pipe length moving from Good to Fair each year | Good Pipes / Time in Good Condition | mile/Year |
| Aging Fair to Poor | Flow | Pipe length moving from Fair to Poor each year | Fair Pipes / Time in Fair Condition | mile/Year |
| Renewal Rate | Flow | Poor pipe replaced each year; returns to Good | MIN(Renewal Budget / Unit Renewal Cost, Poor Pipes / Minimum Renewal Time) | mile/Year |

### Auxiliary variables

| Variable | Definition | Equation | Units |
|--------|-----------|------------|--------|
| Breaks per Year | Main breaks in the whole network per year | Good Pipes × Break Frequency Good + Fair Pipes × Break Frequency Fair + Poor Pipes × Break Frequency Poor | Break/Year |
| Leakage | Real water losses per year | Good Pipes × Leak Rate Good + Fair Pipes × Leak Rate Fair + Poor Pipes × Leak Rate Poor | MG/Year |
| Break Repair Spending | Money spent on repairing breaks | Breaks per Year × Cost per Break | \$/Year |
| Water Loss Cost | Production cost of the water that leaks | Leakage × Unit Cost of Lost Water | \$/Year |
| Reactive Spending | Spending that cannot be postponed | Break Repair Spending + Water Loss Cost | \$/Year |
| Total Budget | Annual budget for the network | Base Budget + STEP(Budget Increase, Policy Start Year) | \$/Year |
| Renewal Budget | Money left for planned renewal | MAX(0, Total Budget − Reactive Spending) | \$/Year |
| Renewal Spending | Money actually spent on renewal | Renewal Rate × Unit Renewal Cost | \$/Year |
| Total Spending | All spending on the network | Reactive Spending + Renewal Spending | \$/Year |
| Total Network Length | Length of all mains | Good Pipes + Fair Pipes + Poor Pipes | mile |
| Poor Pipe Fraction | Share of the network in poor condition | Poor Pipes / Total Network Length | Dmnl |
| Network Break Frequency | Breaks per mile of main per year; multiply by 100 for breaks per 100 miles | Breaks per Year / Total Network Length | Break/(mile*Year) |
| Real Loss Fraction | Leakage as a share of water supplied | Leakage / (Leakage + Billed Consumption) | Dmnl |
| Renewal Backlog Liability | Cost of renewing all poor pipe today | Poor Pipes × Unit Renewal Cost | \$ |
| Total Cost of Ownership | Money spent plus the backlog still to be paid | Cumulative Spending + Renewal Backlog Liability | \$ |

### Constants

| Variable | Definition | Value | Units |
|---------|------------|-------|--------|
| Time in Good Condition | Average time a pipe stays in the Good class | 40 | Year |
| Time in Fair Condition | Average time a pipe stays in the Fair class | 30 | Year |
| Minimum Renewal Time | Shortest time needed to renew the poor pipe available | 1 | Year |
| Break Frequency Good | Breaks per mile per year for good pipe | 0.03 | Break/(mile*Year) |
| Break Frequency Fair | Breaks per mile per year for fair pipe | 0.10 | Break/(mile*Year) |
| Break Frequency Poor | Breaks per mile per year for poor pipe | 0.50 | Break/(mile*Year) |
| Leak Rate Good | Leakage per mile per year for good pipe | 0.4 | MG/(mile*Year) |
| Leak Rate Fair | Leakage per mile per year for fair pipe | 1.3 | MG/(mile*Year) |
| Leak Rate Poor | Leakage per mile per year for poor pipe | 5.0 | MG/(mile*Year) |
| Cost per Break | Average cost of repairing one break | 15,000 | \$/Break |
| Unit Cost of Lost Water | Cost of producing one million gallons of water | 2,000 | \$/MG |
| Unit Renewal Cost | Cost of replacing one mile of main | 1,200,000 | \$/mile |
| Base Budget | Current annual budget | 6,000,000 | \$/Year |
| Budget Increase | Additional annual budget under a policy | 0 | \$/Year |
| Policy Start Year | Year in which the budget increase starts | 2030 | Year |
| Billed Consumption | Water delivered to customers per year | 6,800 | MG/Year |

A stock is an accumulation that you could measure if time stopped. A flow is the rate that fills or drains a stock. An auxiliary variable is calculated from other variables at each moment. A constant does not change during a simulation. Dmnl means dimensionless. MG means million gallons.

The values describe a hypothetical utility. They were chosen so that the 2026 break frequency (12.5 breaks per 100 miles per year), real losses (11%) and renewal rate (0.44% of the network per year) are close to published North American benchmarks; see the references in the Solution.

## Part a: Build the model and run the baseline

Build the model in Vensim PLE by following the separate [Vensim Guide](Vensim-Guide.md). Simulate it from 2026 to 2076 with the values in the tables above and name this run `baseline`.

**Question:** If the budget stays at \$6 million per year, what happens to the network? Support your answer with these four items:

1. How many miles of pipe are in poor condition in 2076, and what share of the network is that?
2. How many breaks per year occur in 2026 and in 2076? What is the Real Loss Fraction in each of those years?
3. In which year does the Renewal Budget reach zero?
4. Show that the model conserves pipe length: Total Network Length must stay at 600 miles.

Include a screenshot of your Vensim sketch. It must show the stocks, the flows, the variables, the arrows with their polarity, and the feedback loops labeled R1, R2, B1, B2 and B3.

## Part b: Policy experiment

The board considers raising the budget by \$8 million per year, to \$14 million. It can do so in 2030, or wait until 2045.

1. Set Budget Increase to 8,000,000 and keep Policy Start Year at 2030. Simulate and name this run `proactive`.
2. Change Policy Start Year to 2045. Simulate and name this run `delayed`.
3. Provide the four graphs listed below. Each graph must show the three runs together.
4. Fill in the comparison table.

| Graph | Variable | What it shows |
|---|-----|---------|
| 1 | Poor Pipes | The size of the renewal backlog |
| 2 | Breaks per Year | The service level seen by customers |
| 3 | Real Loss Fraction | Water lost as a share of water supplied |
| 4 | Renewal Rate | How much pipe the budget actually renews |

| Result | baseline | proactive | delayed |
|---------|---|---|---|
| Poor Pipes in 2076 (miles) | | | |
| Breaks per Year in 2076 | | | |
| Real Loss Fraction in 2076 (%) | | | |
| Cumulative Breaks in 2076 | | | |
| Cumulative Spending in 2076 (\$ million) | | | |
| Renewal Backlog Liability in 2076 (\$ million) | | | |
| Total Cost of Ownership in 2076 (\$ million) | | | |

## Part c: Sensitivity analysis

The deterioration rates and the costs are uncertain. Test how much the result of the `proactive` run depends on them. In every run of this part, keep Budget Increase at 8,000,000 and Policy Start Year at 2030 unless the table says otherwise, and return each parameter to its base value before changing the next one.

**One parameter at a time.** Change each parameter by 20% in both directions and record Poor Pipes in 2076.

| Run name | Parameter changed | Value | Poor Pipes in 2076 (miles) |
|-----|-------|---|---|
| proactive | none (reference) | | |
| cost_low | Unit Renewal Cost | 960,000 | |
| cost_high | Unit Renewal Cost | 1,440,000 | |
| fair_low | Time in Fair Condition | 24 | |
| fair_high | Time in Fair Condition | 36 | |
| break_low | Break Frequency Poor | 0.40 | |
| break_high | Break Frequency Poor | 0.60 | |

**Budget level.** Find the budget that sustains the network.

| Run name | Budget Increase | Total Budget (\$ million per year) | Poor Pipes in 2076 (miles) |
|-----|---|---|---|
| budget_10 | 4,000,000 | 10 | |
| budget_12 | 6,000,000 | 12 | |
| proactive | 8,000,000 | 14 | |

The companion notebook extends this part with a full tornado chart, a continuous budget sweep, a sweep of the start year and a Monte Carlo analysis with 1,000 runs.

## Part d: Interpret the results

Answer each question in two to five sentences. Refer to your graphs, your tables and the feedback loops.

1. **The baseline.** The budget is constant, yet the Renewal Rate falls every year. Explain why, using the flows into and out of Poor Pipes and the loops R1 and R2.
2. **One loop, two directions.** In the `proactive` run the Renewal Rate keeps rising after 2030 although the budget does not change again. Which loop causes this, and why is it called a vicious cycle in one run and a virtuous cycle in the other?
3. **The sustaining budget.** Use your budget runs to estimate the budget at which Poor Pipes in 2076 equals Poor Pipes in 2026. Check the estimate with a hand calculation of the renewal needed to match the aging inflow.
4. **The cost of delay.** Compare `proactive` and `delayed`. How much extra poor pipe and how many extra breaks does each year of delay cause? Why does the same budget buy less renewal in 2045 than in 2030?
5. **Total cost of ownership.** The baseline has the lowest Cumulative Spending. Is it the cheapest strategy? Explain what the Renewal Backlog Liability represents.
6. **Sensitivity.** Which of the three parameters you tested has the largest effect on Poor Pipes in 2076? What does that imply for where the utility should invest in better data or in cost control?
7. **Robustness.** Does any of your sensitivity runs change the ranking of the strategies? Under which combination of conditions would the `proactive` budget not be enough?
8. **Limits of the model.** Name two simplifying assumptions that do not hold for a real utility. For each one, say how you expect the results to change if the assumption were relaxed.

## What to submit

Submit one PDF and your Vensim model file.

- Part a: screenshot of the sketch with polarities and loop labels
- Part a: answers to the four items
- Part b: four graphs, each showing `baseline`, `proactive` and `delayed`
- Part b: completed comparison table
- Part c: the two completed sensitivity tables
- Part d: answers to the eight questions
- The model file (`.mdl`)
