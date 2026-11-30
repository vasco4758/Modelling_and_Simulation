# Modelling_-_Simulation
Mathematica notebooks for a Modelling &amp; Simulation coursework project (DESE71019, Imperial College London) modelling Pacific leatherback turtles and their jellyfish prey as a predator–prey system.

## Notebooks

### 1. `BaseModel.nb`: Logistic Lotka–Volterra model
Builds the jellyfish–leatherback predator–prey model with logistic prey growth, solves it numerically with NDSolve and checks the accuracy of the solution. Non-dimensionalises the system down to two parameters (Γ and J∞), finds the fixed points and analyses their stability with the Jacobian. Plots phase portraits with nullclines and the transcritical bifurcation at J∞ = 1, which sets the threshold for turtle survival.

### 2. `Extensions.nb`: Bycatch, climate forcing and chaos
**Extension 1:** adds a constant bycatch term. Covers the saddle-node tipping point at H_c, the separatrix between recovery and collapse, delayed collapse just past the tipping point, and the maximum sustainable catch with a sensitivity table.
**Extension 2:** adds turtle satiation (Holling type II) and periodic forcing of the jellyfish carrying capacity. Covers the Hopf bifurcation and limit cycle, a bifurcation diagram showing the period-doubling route to chaos, Poincaré maps, the strange attractor and Lyapunov divergence, plus an ensemble bisection showing how climate variability lowers the safe bycatch limit.

Each notebook is laid out step by step with explanatory text, and interactive `Manipulate` sliders let you explore every parameter.
