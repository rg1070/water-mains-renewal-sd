# Vensim Guide

**Aging Water Mains and the Firefighting Trap: a system dynamics model of pipe renewal**

Roozbeh Ghasemi, PhD

[Overview](README.md) | [Problem](Problem.md) | [Vensim Guide](Vensim-Guide.md) | [Solution](Solution.md) | [Python notebook](Water-Mains-Renewal-SD-Model.ipynb)

---

## What you will build

This guide builds the pipe renewal model from the [Problem](Problem.md) document in ten steps. It was written for Vensim® PLE Version 11.1.0, Build: TK-2026-11-20.561. Menu wording can differ slightly in other versions.

The core of your finished sketch should look like the figure below.

![Core structure: aging chain, firefighting loops R1 and R2, balancing loops B1 to B3](figures/model_diagram.png)

*Figure: Core structure: aging chain, firefighting loops R1 and R2, balancing loops B1 to B3*

Thick arrows are flows, drawn with the Rate tool. Thin arrows are causal links, drawn with the Arrow tool. The figure leaves out the constants and the result variables so that the loops are easy to see; you will add them in Steps 4 and 5.

**Layout advice.** Put the three pipe stocks in a row across the top of the sketch. Put the spending variables below them and the budget variables at the right. Keep the result variables (the two accumulating stocks and the performance indicators) together at the bottom.

## Step 1: New model and time settings

1. Open Vensim PLE and choose File > New Model. The Model Settings dialog opens.
2. Enter the four settings in the table below.
3. Click OK. You now have an empty sketch.

| Setting | Value |
|---|---|
| INITIAL TIME | 2026 |
| FINAL TIME | 2076 |
| TIME STEP | 0.0625 |
| Units for Time | Year |

Save the model now with File > Save As, for example as `water_mains_renewal.mdl`.

## Step 2: Stocks

Select the Box Variable tool on the sketch toolbar. Click on the sketch, type the name and press Enter.

In a row across the top, from left to right:

1. `Good Pipes`
2. `Fair Pipes`
3. `Poor Pipes`

At the bottom of the sketch:

4. `Cumulative Breaks`
5. `Cumulative Spending`

## Step 3: Flows

Select the Rate tool.

1. Click once on `Good Pipes`, then once on `Fair Pipes`. Type `Aging Good to Fair` and press Enter.
2. Click once on `Fair Pipes`, then once on `Poor Pipes`. Type `Aging Fair to Poor` and press Enter.
3. Click once on `Poor Pipes`, then once on `Good Pipes`. Type `Renewal Rate` and press Enter.

The third flow crosses the sketch from right to left. To route it over the top of the stocks as in the figure, hold Shift and click on empty space to place a corner before you click on `Good Pipes`. You can also drag the pipe afterward with the Move/Size tool.

## Step 4: Variables

Select the Variable tool and add the names in the two tables below. Place each constant close to the variable it feeds.

**Auxiliary variables (15)**

| Group | Names |
|----|-----------|
| Failures | `Breaks per Year`, `Leakage` |
| Spending | `Break Repair Spending`, `Water Loss Cost`, `Reactive Spending`, `Renewal Spending`, `Total Spending` |
| Budget | `Total Budget`, `Renewal Budget` |
| Results | `Total Network Length`, `Poor Pipe Fraction`, `Network Break Frequency`, `Real Loss Fraction`, `Renewal Backlog Liability`, `Total Cost of Ownership` |

**Constants (16)**

| Group | Names |
|----|-----------|
| Deterioration | `Time in Good Condition`, `Time in Fair Condition`, `Minimum Renewal Time` |
| Break frequency | `Break Frequency Good`, `Break Frequency Fair`, `Break Frequency Poor` |
| Leak rate | `Leak Rate Good`, `Leak Rate Fair`, `Leak Rate Poor` |
| Costs | `Cost per Break`, `Unit Cost of Lost Water`, `Unit Renewal Cost` |
| Budget policy | `Base Budget`, `Budget Increase`, `Policy Start Year` |
| Demand | `Billed Consumption` |

**Tip.** Some variables are used in several places, for example `Poor Pipes` and `Unit Renewal Cost`. To avoid long arrows across the sketch, use the Shadow Variable tool to place a copy of an existing variable near the place where it is needed.

## Step 5: Arrows and polarity

Select the Arrow tool. Click the source variable once, then the target once. To set the polarity, right-click the arrowhead and choose + or − under Polarity. A + means the two variables move in the same direction; a − means they move in opposite directions.

**5a. Aging chain and failures**

| From | To | Polarity |
|-----|-----|--|
| Good Pipes | Aging Good to Fair | + |
| Time in Good Condition | Aging Good to Fair | − |
| Fair Pipes | Aging Fair to Poor | + |
| Time in Fair Condition | Aging Fair to Poor | − |
| Good Pipes, Fair Pipes, Poor Pipes (3 arrows) | Breaks per Year | + |
| Break Frequency Good, Break Frequency Fair, Break Frequency Poor (3 arrows) | Breaks per Year | + |
| Good Pipes, Fair Pipes, Poor Pipes (3 arrows) | Leakage | + |
| Leak Rate Good, Leak Rate Fair, Leak Rate Poor (3 arrows) | Leakage | + |

**5b. Spending, budget and renewal**

| From | To | Polarity |
|-----|-----|--|
| Breaks per Year | Break Repair Spending | + |
| Cost per Break | Break Repair Spending | + |
| Leakage | Water Loss Cost | + |
| Unit Cost of Lost Water | Water Loss Cost | + |
| Break Repair Spending | Reactive Spending | + |
| Water Loss Cost | Reactive Spending | + |
| Base Budget | Total Budget | + |
| Budget Increase | Total Budget | + |
| Policy Start Year | Total Budget | − |
| Total Budget | Renewal Budget | + |
| Reactive Spending | Renewal Budget | − |
| Renewal Budget | Renewal Rate | + |
| Unit Renewal Cost | Renewal Rate | − |
| Poor Pipes | Renewal Rate | + |
| Minimum Renewal Time | Renewal Rate | − |

**5c. Results**

| From | To | Polarity |
|-----|-----|--|
| Renewal Rate | Renewal Spending | + |
| Unit Renewal Cost | Renewal Spending | + |
| Reactive Spending | Total Spending | + |
| Renewal Spending | Total Spending | + |
| Breaks per Year | Cumulative Breaks | + |
| Total Spending | Cumulative Spending | + |
| Good Pipes, Fair Pipes, Poor Pipes (3 arrows) | Total Network Length | + |
| Poor Pipes | Poor Pipe Fraction | + |
| Total Network Length | Poor Pipe Fraction | − |
| Breaks per Year | Network Break Frequency | + |
| Total Network Length | Network Break Frequency | − |
| Leakage | Real Loss Fraction | + |
| Billed Consumption | Real Loss Fraction | − |
| Poor Pipes | Renewal Backlog Liability | + |
| Unit Renewal Cost | Renewal Backlog Liability | + |
| Cumulative Spending | Total Cost of Ownership | + |
| Renewal Backlog Liability | Total Cost of Ownership | + |

To curve an arrow, switch to the Move/Size tool (the hand) and drag the small circle in the middle of the arrow.

## Step 6: Equations

Select the Equations tool. Every variable that still needs an equation is highlighted. Click each one, fill in the equation and the units from the tables below, then click OK. Type numbers without commas. Lengths are in miles and water volumes are in million gallons (MG).

**Stocks.** For the three pipe stocks, Vensim has already written the flows into the equation box because you drew them with the Rate tool. Check that it matches the table and type only the initial value. For the two accumulating stocks, type the equation yourself.

| Variable | Equation | Initial value | Units |
|------|-------------|---|---|
| Good Pipes | `Renewal Rate-Aging Good to Fair` | 300 | mile |
| Fair Pipes | `Aging Good to Fair-Aging Fair to Poor` | 210 | mile |
| Poor Pipes | `Aging Fair to Poor-Renewal Rate` | 90 | mile |
| Cumulative Breaks | `Breaks per Year` | 0 | Break |
| Cumulative Spending | `Total Spending` | 0 | \$ |

**Flows**

| Variable | Equation | Units |
|------|--------------|-----|
| Aging Good to Fair | `Good Pipes/Time in Good Condition` | mile/Year |
| Aging Fair to Poor | `Fair Pipes/Time in Fair Condition` | mile/Year |
| Renewal Rate | `MIN(Renewal Budget/Unit Renewal Cost, Poor Pipes/Minimum Renewal Time)` | mile/Year |

**Auxiliary variables**

| Variable | Equation | Units |
|------|--------------|-----|
| Breaks per Year | `Good Pipes*Break Frequency Good+Fair Pipes*Break Frequency Fair+Poor Pipes*Break Frequency Poor` | Break/Year |
| Leakage | `Good Pipes*Leak Rate Good+Fair Pipes*Leak Rate Fair+Poor Pipes*Leak Rate Poor` | MG/Year |
| Break Repair Spending | `Breaks per Year*Cost per Break` | \$/Year |
| Water Loss Cost | `Leakage*Unit Cost of Lost Water` | \$/Year |
| Reactive Spending | `Break Repair Spending+Water Loss Cost` | \$/Year |
| Total Budget | `Base Budget+STEP(Budget Increase, Policy Start Year)` | \$/Year |
| Renewal Budget | `MAX(0, Total Budget-Reactive Spending)` | \$/Year |
| Renewal Spending | `Renewal Rate*Unit Renewal Cost` | \$/Year |
| Total Spending | `Reactive Spending+Renewal Spending` | \$/Year |
| Total Network Length | `Good Pipes+Fair Pipes+Poor Pipes` | mile |
| Poor Pipe Fraction | `Poor Pipes/Total Network Length` | Dmnl |
| Network Break Frequency | `Breaks per Year/Total Network Length` | Break/(mile*Year) |
| Real Loss Fraction | `Leakage/(Leakage+Billed Consumption)` | Dmnl |
| Renewal Backlog Liability | `Poor Pipes*Unit Renewal Cost` | \$ |
| Total Cost of Ownership | `Cumulative Spending+Renewal Backlog Liability` | \$ |

**Constants**

| Variable | Value | Units |
|-----|---|---|
| Time in Good Condition | `40` | Year |
| Time in Fair Condition | `30` | Year |
| Minimum Renewal Time | `1` | Year |
| Break Frequency Good | `0.03` | Break/(mile*Year) |
| Break Frequency Fair | `0.1` | Break/(mile*Year) |
| Break Frequency Poor | `0.5` | Break/(mile*Year) |
| Leak Rate Good | `0.4` | MG/(mile*Year) |
| Leak Rate Fair | `1.3` | MG/(mile*Year) |
| Leak Rate Poor | `5` | MG/(mile*Year) |
| Cost per Break | `15000` | \$/Break |
| Unit Cost of Lost Water | `2000` | \$/MG |
| Unit Renewal Cost | `1.2e+06` | \$/mile |
| Base Budget | `6e+06` | \$/Year |
| Budget Increase | `0` | \$/Year |
| Policy Start Year | `2030` | Year |
| Billed Consumption | `6800` | MG/Year |

Instead of typing a variable name inside an equation, you can click it in the list of input variables in the equation editor; this avoids spelling mistakes.

## Step 7: Feedback loop labels

The model has two reinforcing loops and three balancing loops. Label each one on the sketch.

1. Select the Comment tool and click in the empty space inside the loop.
2. In the dialog, choose a loop shape (Loop Clkwse or Loop Counter, matching the direction of the loop) and type the label.
3. Click OK.

| Label | Type | Path | Meaning |
|---|-----|-----------|-----------|
| R1 | Reinforcing | Poor Pipes → Breaks per Year → Break Repair Spending → Reactive Spending → Renewal Budget → Renewal Rate → Poor Pipes | Firefighting trap through breaks |
| R2 | Reinforcing | Poor Pipes → Leakage → Water Loss Cost → Reactive Spending → Renewal Budget → Renewal Rate → Poor Pipes | Firefighting trap through leakage |
| B1 | Balancing | Good Pipes → Aging Good to Fair → Good Pipes | Aging drains the good class |
| B2 | Balancing | Fair Pipes → Aging Fair to Poor → Fair Pipes | Aging drains the fair class |
| B3 | Balancing | Poor Pipes → Renewal Rate → Poor Pipes | Renewal is limited by the poor pipe available |

To check the polarity of R1, multiply the signs around the loop. There are two negative links: Reactive Spending to Renewal Budget, and the Renewal Rate outflow that drains Poor Pipes. Two negatives make a positive, so the loop is reinforcing.

To have Vensim list the loops for you, click `Poor Pipes` to select it and then click the Loops tool on the analysis toolbar at the left.

## Step 8: Check and run the baseline

1. Choose Model > Check Model. The message should say the model is OK.
2. Choose Model > Units Check. The message should say the units are OK.
3. In the run name box on the top toolbar, replace `Current` with `baseline`.
4. Click Simulate.
5. Click `Poor Pipes` on the sketch to select it, then click the Graph tool on the analysis toolbar at the left. Repeat for `Breaks per Year`, `Real Loss Fraction`, `Renewal Budget` and `Renewal Rate`.
6. To read exact numbers, select a variable and click the Table tool on the same toolbar.

**Check your model before you continue.** In 2026 the model must give these values:

| Variable | Value in 2026 |
|-----|---|
| Breaks per Year | 75 |
| Leakage | 843 |
| Reactive Spending | 2,811,000 |
| Renewal Rate | about 2.66 |
| Total Network Length | 600 in every year |

Over time, Poor Pipes should rise steadily and the Renewal Rate should fall. If Check Model reports an error, open the Equations tool again and compare each equation with the tables in Step 6. If Total Network Length is not constant, one of the three pipe stocks has a wrong flow.

## Step 9: Policy experiment and comparison graphs

This step produces the runs and the graphs for Part b of the Problem.

1. Select the Equations tool, click `Budget Increase`, change the value from `0` to `8e+06` and click OK.
2. In the run name box, replace `baseline` with `proactive`. This keeps the first run instead of overwriting it.
3. Click Simulate.
4. Change `Policy Start Year` from `2030` to `2045`, change the run name to `delayed` and click Simulate.
5. Click `Poor Pipes` and then the Graph tool. The graph now shows three lines, one for each run. Repeat for `Breaks per Year`, `Real Loss Fraction` and `Renewal Rate`.
6. Save each graph for your report: use the copy or export button in the graph window, or take a screenshot.
7. Use the Table tool on `Cumulative Breaks`, `Cumulative Spending`, `Renewal Backlog Liability` and `Total Cost of Ownership` to read the 2076 values for the comparison table.
8. Set `Policy Start Year` back to `2030`.

If a graph shows fewer lines than expected, open the Control Panel, go to the Datasets tab and make sure `baseline`, `proactive` and `delayed` are in the loaded list.

## Step 10: Sensitivity runs

This step produces the runs for Part c of the Problem. Each run changes one constant, so the procedure is the same every time:

1. Make sure `Budget Increase` is `8e+06` and `Policy Start Year` is `2030`.
2. Change one constant to the value in the table.
3. Type the run name and click Simulate.
4. Read `Poor Pipes` in 2076 with the Table tool.
5. Return the constant to its base value before the next run.

| Run name | Constant | Value | Base value |
|----|------|---|---|
| cost_low | Unit Renewal Cost | `960000` | `1.2e+06` |
| cost_high | Unit Renewal Cost | `1.44e+06` | `1.2e+06` |
| fair_low | Time in Fair Condition | `24` | `30` |
| fair_high | Time in Fair Condition | `36` | `30` |
| break_low | Break Frequency Poor | `0.4` | `0.5` |
| break_high | Break Frequency Poor | `0.6` | `0.5` |
| budget_10 | Budget Increase | `4e+06` | `8e+06` |
| budget_12 | Budget Increase | `6e+06` | `8e+06` |

To keep the graphs readable, load only the runs you want to compare in the Control Panel, on the Datasets tab.

**Faster exploration.** Instead of editing a constant with the Equations tool, you can change it for a single run in the simulation setup mode, where the constants are highlighted on the sketch, or move its slider in SyntheSim and watch the graphs respond immediately.

**Beyond one parameter at a time.** The companion Jupyter notebook implements the same equations in Python and adds a tornado chart for seven parameters, a continuous sweep of the budget and of the start year, and a Monte Carlo analysis with 1,000 runs.

When you finish, set every constant back to its base value so that the saved model matches the Problem.
