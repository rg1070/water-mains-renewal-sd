# Aging Water Mains and the Firefighting Trap: Solution

**A system dynamics model of pipe renewal, breaks, leakage and budget**

Roozbeh Ghasemi, PhD

[Overview](README.md) | [Problem](Problem.md) | [Vensim Guide](Vensim-Guide.md) | [Solution](Solution.md) | [Python notebook](Water-Mains-Renewal-SD-Model.ipynb)

---

## Summary

A water utility with 600 miles of mains and a fixed budget of \$6 million per year is caught in a reinforcing loop: break repairs and leakage take a growing share of the budget, less money is left for renewal, and the network deteriorates faster. The model shows that renewal stops completely in 2065 and that 58% of the network is in poor condition by 2076.

Raising the budget to \$14 million per year from 2030 reverses the trend and is the cheapest strategy once the renewal backlog is counted. Waiting until 2045 leaves about 15 times more poor pipe in 2076. The conclusion holds in all 1,000 Monte Carlo runs.

The model was built in Vensim® PLE Version 11.1.0, Build: TK-2026-11-20.561. The graphs in this document were produced by the companion Jupyter notebook, which implements the same equations with the same Euler integration and time step.

## The model

Pipe length is held in three condition classes that form an aging chain: Good Pipes, Fair Pipes and Poor Pipes. Pipes age from good to fair and from fair to poor. Renewal replaces poor pipe with new pipe, which returns to the good class, so the total length is conserved. Breaks and leakage depend on how much pipe is in each class. Their cost is paid first, and renewal receives the rest of the budget.

![Stock and flow diagram with polarities and feedback loops](figures/model_diagram.png)

*Figure: Stock and flow diagram with polarities and feedback loops*

### Equations and values

Time settings: INITIAL TIME = 2026, FINAL TIME = 2076, TIME STEP = 0.0625, Units for Time = Year.

| Variable | Equation | Initial value | Units |
|-------|-------------|---|------|
| Good Pipes | `Renewal Rate-Aging Good to Fair` | 300 | mile |
| Fair Pipes | `Aging Good to Fair-Aging Fair to Poor` | 210 | mile |
| Poor Pipes | `Aging Fair to Poor-Renewal Rate` | 90 | mile |
| Cumulative Breaks | `Breaks per Year` | 0 | Break |
| Cumulative Spending | `Total Spending` | 0 | \$ |
| Aging Good to Fair | `Good Pipes/Time in Good Condition` | | mile/Year |
| Aging Fair to Poor | `Fair Pipes/Time in Fair Condition` | | mile/Year |
| Renewal Rate | `MIN(Renewal Budget/Unit Renewal Cost, Poor Pipes/Minimum Renewal Time)` | | mile/Year |
| Breaks per Year | `Good Pipes*Break Frequency Good+Fair Pipes*Break Frequency Fair+Poor Pipes*Break Frequency Poor` | | Break/Year |
| Leakage | `Good Pipes*Leak Rate Good+Fair Pipes*Leak Rate Fair+Poor Pipes*Leak Rate Poor` | | MG/Year |
| Break Repair Spending | `Breaks per Year*Cost per Break` | | \$/Year |
| Water Loss Cost | `Leakage*Unit Cost of Lost Water` | | \$/Year |
| Reactive Spending | `Break Repair Spending+Water Loss Cost` | | \$/Year |
| Total Budget | `Base Budget+STEP(Budget Increase, Policy Start Year)` | | \$/Year |
| Renewal Budget | `MAX(0, Total Budget-Reactive Spending)` | | \$/Year |
| Renewal Spending | `Renewal Rate*Unit Renewal Cost` | | \$/Year |
| Total Spending | `Reactive Spending+Renewal Spending` | | \$/Year |
| Total Network Length | `Good Pipes+Fair Pipes+Poor Pipes` | | mile |
| Poor Pipe Fraction | `Poor Pipes/Total Network Length` | | Dmnl |
| Network Break Frequency | `Breaks per Year/Total Network Length` | | Break/(mile*Year) |
| Real Loss Fraction | `Leakage/(Leakage+Billed Consumption)` | | Dmnl |
| Renewal Backlog Liability | `Poor Pipes*Unit Renewal Cost` | | \$ |
| Total Cost of Ownership | `Cumulative Spending+Renewal Backlog Liability` | | \$ |

| Constant | Value | Units |
|-----|---|---|
| Time in Good Condition | 40 | Year |
| Time in Fair Condition | 30 | Year |
| Minimum Renewal Time | 1 | Year |
| Break Frequency Good, Fair, Poor | 0.03, 0.10, 0.50 | Break/(mile*Year) |
| Leak Rate Good, Fair, Poor | 0.4, 1.3, 5.0 | MG/(mile*Year) |
| Cost per Break | 15,000 | \$/Break |
| Unit Cost of Lost Water | 2,000 | \$/MG |
| Unit Renewal Cost | 1,200,000 | \$/mile |
| Base Budget | 6,000,000 | \$/Year |
| Budget Increase | 0 (baseline); 8,000,000 (policy runs) | \$/Year |
| Policy Start Year | 2030 (proactive); 2045 (delayed) | Year |
| Billed Consumption | 6,800 | MG/Year |

### Feedback loops

| Label | Type | Path | Meaning |
|---|-----|-----------|-----------|
| R1 | Reinforcing | Poor Pipes → Breaks per Year → Break Repair Spending → Reactive Spending → Renewal Budget → Renewal Rate → Poor Pipes | Firefighting trap through breaks: more poor pipe means more repair spending, less money for renewal and even more poor pipe |
| R2 | Reinforcing | Poor Pipes → Leakage → Water Loss Cost → Reactive Spending → Renewal Budget → Renewal Rate → Poor Pipes | The same trap through leakage |
| B1 | Balancing | Good Pipes → Aging Good to Fair → Good Pipes | Aging drains the good class |
| B2 | Balancing | Fair Pipes → Aging Fair to Poor → Fair Pipes | Aging drains the fair class |
| B3 | Balancing | Poor Pipes → Renewal Rate → Poor Pipes | Renewal cannot exceed the poor pipe available; active only when the backlog is nearly cleared |

R1 and R2 are an example of the capability trap described by Repenning and Sterman (2001): reactive work crowds out the proactive work that would have reduced the need for reactive work.

### How the starting point compares with published benchmarks

| Indicator | This model in 2026 | Published benchmark |
|-----|-----|-------|
| Break frequency | 12.5 breaks per 100 miles per year | 11.1 per 100 miles for all mains and 13.3 for distribution mains (Barfuss, 2023) |
| Real losses | 11.0% of water supplied | 11% average reported leakage (Barfuss, 2023) |
| Renewal rate | 0.44% of the network per year | about 0.5% to 0.8% per year, a 125 to 200 year cycle (Folkman, 2018; Barfuss, 2023) |
| Unit renewal cost | \$1.2 million per mile | \$1 million per mile assumed by Barfuss (2023); individual utilities report more |
| Cost per break | \$15,000 | about \$10,000 implied by \$2.6 billion per year for 260,000 breaks (Landers, 2024); the model value adds an allowance for restoration and overtime |

## Part a: Baseline run

**With the budget fixed at \$6 million per year, the network deteriorates steadily, the renewal budget is squeezed to zero in 2065, and by 2076 more than half of the network is in poor condition.**

1. **Poor pipe.** Poor Pipes rises from 90 miles in 2026 to about 348 miles in 2076, which is 58% of the network.
2. **Breaks and losses.** Breaks per Year rises from 75 to about 192, which is from 12.5 to 32 breaks per 100 miles. The Real Loss Fraction rises from 11.0% to 22.5%.
3. **Renewal budget.** The Renewal Budget falls from \$3.2 million per year in 2026 to zero in 2065. After that, Reactive Spending alone exceeds the budget; it reaches \$6.8 million per year in 2076.
4. **Conservation.** Total Network Length stays at 600 miles in every year, because every flow that leaves one pipe stock enters another.

Lengths are in miles, spending in \$ million per year and the Renewal Rate in miles per year.

| Year | Good | Fair | Poor | Breaks/yr | Real loss % | Reactive | Renewal budget | Renewal rate |
|---|---|---|---|-----|-----|-----|-------|------|
| 2026 | 300 | 210 | 90 | 75 | 11.0 | 2.8 | 3.2 | 2.7 |
| 2040 | 237 | 206 | 157 | 106 | 14.4 | 3.9 | 2.1 | 1.8 |
| 2050 | 197 | 194 | 209 | 130 | 16.8 | 4.7 | 1.3 | 1.1 |
| 2060 | 160 | 176 | 264 | 154 | 19.2 | 5.5 | 0.5 | 0.4 |
| 2076 | 108 | 144 | 348 | 192 | 22.5 | 6.8 | 0.0 | 0.0 |

![Baseline: network condition (left) and how the budget is spent (right)](figures/fig1_baseline.png)

*Figure: Baseline: network condition (left) and how the budget is spent (right)*

The sketch required for Part a is the stock and flow diagram shown above, completed with the constants and the result variables.

## Part b: Policy experiment

Budget Increase is set to \$8 million per year. The run `proactive` starts the increase in 2030 and the run `delayed` starts it in 2045.

### Comparison table

| Result | baseline | proactive | delayed |
|---------|---|---|---|
| Poor Pipes in 2076 (miles) | 348 | 8 | 119 |
| Breaks per Year in 2076 | 192 | 39 | 88 |
| Real Loss Fraction in 2076 (%) | 22.5 | 6.8 | 12.4 |
| Renewal Rate in 2076 (miles/Year) | 0.0 | 8.0 | 9.0 |
| Cumulative Breaks in 2076 | 6,635 | 3,063 | 5,038 |
| Cumulative Spending in 2076 (\$ million) | 304 | 658 | 548 |
| Renewal Backlog Liability in 2076 (\$ million) | 418 | 10 | 143 |
| Total Cost of Ownership in 2076 (\$ million) | 722 | 668 | 691 |

### Graphs

![Poor Pipes, Breaks per Year, Real Loss Fraction and Renewal Rate for the three runs](figures/fig2_policy.png)

*Figure: Poor Pipes, Breaks per Year, Real Loss Fraction and Renewal Rate for the three runs*

![Total cost of ownership: money spent plus the renewal backlog remaining in 2076](figures/fig3_tco.png)

*Figure: Total cost of ownership: money spent plus the renewal backlog remaining in 2076*

## Part c: Sensitivity analysis

### One parameter at a time

Each parameter is changed by 20% in both directions in the `proactive` run.

| Run name | Parameter changed | Value | Poor Pipes in 2076 (miles) |
|-----|-------|---|---|
| proactive | none (reference) | | 8 |
| cost_low | Unit Renewal Cost | 960,000 | 8 |
| cost_high | Unit Renewal Cost | 1,440,000 | 83 |
| fair_low | Time in Fair Condition | 24 | 55 |
| fair_high | Time in Fair Condition | 36 | 7 |
| break_low | Break Frequency Poor | 0.40 | 8 |
| break_high | Break Frequency Poor | 0.60 | 8 |

The notebook repeats this test for seven parameters and two outputs:

![One-at-a-time sensitivity of the proactive strategy to changes of plus or minus 20%](figures/fig4_tornado.png)

*Figure: One-at-a-time sensitivity of the proactive strategy to changes of plus or minus 20%*

### Budget level

| Run name | Budget Increase | Total Budget (\$ million per year) | Poor Pipes in 2076 (miles) |
|-----|---|---|---|
| baseline | 0 | 6 | 348 |
| budget_10 | 4,000,000 | 10 | 176 |
| budget_12 | 6,000,000 | 12 | 88 |
| proactive | 8,000,000 | 14 | 8 |

![Poor Pipes in 2076 against the annual budget applied from 2030](figures/fig5_budget_sweep.png)

*Figure: Poor Pipes in 2076 against the annual budget applied from 2030*

### Start year

![Effect of the year in which the USD 8 million increase starts](figures/fig6_delay.png)

*Figure: Effect of the year in which the \$8 million increase starts*

### Monte Carlo analysis

Seven uncertain parameters are sampled independently from uniform distributions within plus or minus 20% of their base values. The baseline and the proactive strategy are each simulated 1,000 times with the same samples.

| Result in 2076 | baseline | proactive |
|---------|---|---|
| Breaks per Year, 5th percentile | 148 | 37 |
| Breaks per Year, median | 188 | 41 |
| Breaks per Year, 95th percentile | 233 | 82 |
| Poor Pipes, 5th percentile (miles) | 287 | 7 |
| Poor Pipes, median (miles) | 345 | 9 |
| Poor Pipes, 95th percentile (miles) | 394 | 98 |
| Share of runs ending with more poor pipe than in 2026 (%) | 100 | 7 |

The proactive strategy has the lower Total Cost of Ownership in all 1,000 runs.

![Monte Carlo results: median with 50% and 90% bands](figures/fig7_monte_carlo.png)

*Figure: Monte Carlo results: median with 50% and 90% bands*

![Rank correlation between each uncertain parameter and Cumulative Breaks](figures/fig8_rank_correlation.png)

*Figure: Rank correlation between each uncertain parameter and Cumulative Breaks*

## Part d: Interpretation

**1. The baseline.** In 2026 about 7.0 miles of pipe per year enters the poor class (210 miles / 30 years), but the budget renews only 2.7 miles per year, so Poor Pipes grows. More poor pipe raises breaks and leakage, and Reactive Spending rises from \$2.8 million to \$6.8 million per year. Because renewal receives only what is left, the Renewal Budget shrinks every year and reaches zero in 2065. Nobody decided to stop renewing pipes. The loops R1 and R2 made that decision: under-investment in one year raises mandatory spending in the next.

**2. One loop, two directions.** The loops R1 and R2 cause it. In the `proactive` run renewal (9.1 miles per year) exceeds the aging inflow, so Poor Pipes falls, Reactive Spending falls from \$3.1 million to \$1.6 million per year, and the money released is added to renewal. The Renewal Rate therefore rises to 10.0 miles per year by 2060 without any further budget increase. A reinforcing loop amplifies change in whichever direction it is pushed. Below the sustaining budget it is a vicious cycle; above it, the same structure is a virtuous cycle. Once the backlog is cleared in the 2070s, loop B3 takes over and renewal is limited to the roughly 8 miles that turn poor each year.

**3. The sustaining budget.** Poor Pipes in 2076 is 176 miles at \$10 million, 88 miles at \$12 million and 8 miles at \$14 million, so each \$1 million per year removes about 44 miles. Poor Pipes in 2076 equals the 2026 value of 90 miles at about \$12 million. By hand: holding Poor Pipes constant requires renewing the aging inflow of about 7 miles per year, which costs about \$8.4 million, on top of about \$3.1 million of Reactive Spending, which gives \$11.5 million. The simulated value is slightly higher because poor pipe keeps growing until the increase starts in 2030. The sustaining budget is therefore roughly double the current budget.

**4. The cost of delay.** Starting in 2045 instead of 2030 leaves 119 miles of poor pipe in 2076 instead of 8 miles, and adds about 1,975 breaks. That is about 7.4 miles of poor pipe and about 130 breaks for every year of delay. The same budget buys less renewal in 2045 because the network is in worse condition by then: Poor Pipes has reached 183 miles, Reactive Spending is higher, and only 8.1 miles per year can be renewed instead of 9.1.

**5. Total cost of ownership.** No. The baseline spends the least cash (\$304 million against \$658 million for `proactive`), but it leaves 348 miles of poor pipe that still has to be renewed at a cost of \$418 million. This Renewal Backlog Liability is a debt passed to future ratepayers. Counting it, the baseline is the most expensive strategy (\$722 million) and `proactive` is the cheapest (\$668 million), while also avoiding about 3,570 breaks and holding real losses at 6.8% instead of 22.5%.

**6. Sensitivity.** Unit Renewal Cost has the largest effect: a 20% increase raises Poor Pipes in 2076 from 8 miles to 83 miles, because the same budget buys fewer miles. Time in Fair Condition is second: if pipes deteriorate 20% faster, the result is 55 miles. Break Frequency Poor has no visible effect on the amount of poor pipe, although it matters for the number of breaks. The risk is one-sided: favorable changes make almost no difference because the base case already clears the backlog. The utility should therefore invest in controlling unit renewal cost, for example with trenchless methods and by bundling work with road projects, and in condition assessment that narrows the uncertainty in deterioration rates.

**7. Robustness.** No run changes the ranking: `proactive` remains far better than the baseline in every single-parameter test, and in the Monte Carlo analysis it has the lower Total Cost of Ownership in all 1,000 runs. The budget is not always sufficient, however. In 7% of the Monte Carlo runs the network still ends with more poor pipe than in 2026. These are the runs that combine high renewal cost with fast deterioration, so the utility should monitor both during the first years of the program and adjust the budget if they turn out worse than assumed.

**8. Limits of the model.** Any two of the following earn full credit:

- **Three condition classes with first-order aging.** Real networks are managed by material, diameter and installation decade, with survival curves such as Weibull. A cohort model would produce replacement waves that arrive later and more abruptly than the smooth growth shown here.
- **No prioritization.** Renewal is applied to the poor class as a whole. Risk-based selection of pipes by likelihood and consequence of failure would reduce breaks faster for the same budget.
- **No discounting or inflation.** A positive discount rate favors deferral, while construction cost escalation favors early action. Both should be added before using the totals in a financial plan.
- **Exogenous budget and demand.** A rate increase large enough to double the budget affects affordability and consumption, which would feed back on revenue.
- **Deterministic breaks and pressure-independent leakage.** Pressure management and active leak detection are alternatives to renewal that would lower Reactive Spending without replacing pipe.

## References

- Barfuss, S. L. (2023). *Water Main Break Rates in the USA and Canada: A Comprehensive Study*. Utah State University, Utah Water Research Laboratory. https://digitalcommons.usu.edu/water_rep/682
- Folkman, S. (2018). *Water Main Break Rates in the USA and Canada: A Comprehensive Study*. Utah State University.
- Landers, J. (2024). Breaking water mains present US, Canada with \$452B problem. *Civil Engineering Magazine*, ASCE.
- American Water Works Association (2012). *Buried No Longer: Confronting America's Water Infrastructure Challenge*.
- Repenning, N. P., and Sterman, J. D. (2001). Nobody ever gets credit for fixing problems that never happened: creating and sustaining process improvement. *California Management Review*, 43(4), 64 to 88.
- Sterman, J. D. (2000). *Business Dynamics: Systems Thinking and Modeling for a Complex World*. McGraw-Hill.
- Ventana Systems, Inc. Vensim® PLE Version 11.1.0, Build: TK-2026-11-20.561. https://vensim.com
