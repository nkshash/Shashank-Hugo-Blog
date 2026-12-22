---
title: "Multi-Objective Optimization of a Power Generation Mix"
date: 2022-12-01
weight: 4
kicker: "Optimization & Modelling"
description: "Choosing how many plants of each type to build, balancing power output, economic cost and environmental impact with a genetic algorithm."
tech: ["Python", "pymoo", "NSGA-II", "NumPy", "pandas", "Plotly", "Google Colab"]
repo : "https://github.com/nkshash/optimization-project_multi"
---

## Overview

A power system has to meet demand, cost as little as possible and do as little environmental damage as possible, and these goals pull in different directions. I modelled seven generation types (wind, solar, coal, petroleum, natural gas, hydro and nuclear) and searched for good combinations of them.

## The model

- **Inputs:** physical and plant parameters for each source type, such as wind speed and blade radius for wind, panel area and radiation for solar, and fuel mass, efficiency and calorific value for the thermal and nuclear plants.
- **Decision variables:** the number of plants of each type, as integers from 0 to 1,000.
- **Objectives:** maximise total power output, minimise economic cost, and minimise environmental impact.
- **Constraints:** the plant mix must meet a monthly power requirement and respect a storage-capacity limit.

## Method

- Formulated the problem as a three-objective, mixed-variable optimization in `pymoo`.
- Solved it with NSGA-II to approximate the Pareto front of trade-offs.
- Visualised the trade-offs between power, cost and environmental impact in an interactive 3D Plotly scatter plot.
- Picked a single compromise solution from the front using an Augmented Scalarization Function (ASF), with weights that put the most emphasis on economic cost.

## What I learned

Optimization rarely has one right answer. The result is a set of trade-offs, and the final choice depends on weights that someone has to justify. It also showed me how much the answer depends on the model's inputs and assumptions.
