# Overview

The **simulate phase** is responsible for actually running the simulated city. It uses a `while` loop to continuously run the simulation.

The process begins with outputting the initial state of the city using the `Print()` function in `Simulate.cpp`. Based on the `refreshRate` and `timeLimit` from `config.txt`, the city updates visually until either:
- No changes occur in two consecutive cycles, or
- The time limit is reached.

The `Simulate()` function iterates through each Industrial, Commercial, and Residential cell to check if updates are needed. After each cycle, it evaluates repeat conditions before continuing or moving to the Analyze phase.

---

## High Level Visual Overview
<p align="center">
<img src="https://github.com/user-attachments/assets/11a907e2-c519-4d38-b9a2-858e39915076" />
</p>
---


## Data Objects and Functions

### Simulation Class

This class contains:

- A private data member:  
  `int currentTimeStep;`  
  with standard getters, setters, and a default constructor.

- Three main functions:
  - `RunSimulation()`
  - `UpdateCity()`
  - `SpreadPollution()`

---

### `void RunSimulation(Region simulatedRegion)`

This function operates using a `while` loop, checking whether the time limit has been met or if two cycles pass with no changes. Within each loop, it calls:

- `UpdateCity()`
- `SpreadPollution()`
- `SimulateWind()`

---

### `void UpdateCity(Region& region, vector<Cell*> orderedCells)`

- Iterates through **Residential**, **Industrial**, and **Commercial** cells.
- Checks for growth conditions and updates populations accordingly.
- Applies happiness conditions for Residential cells.
- Tracks changes to population, workers, and goods using a vector to apply changes only at the end of the time step (avoiding exponential growth).
- Subtracts population, available goods, and available workers immediately once growth conditions are met.
- Triggers `SpreadPollution()` if applicable.

---

### `void SpreadPollution()`

Expands pollution to neighboring cells based on the **population** of the current cell.

---

### `vector<Cell*> FindAdjacentCells(Region& region, Cell* centerCell)`

Returns a vector of `Cell*` objects that are a distance of 1 from the `centerCell`.  
Used for both pollution updates and growth condition checks.

---

### `void SimulateWind(Region& region)`

Iterates over each cell in the region:
- If a cell’s pollution is ≥ 2, it increases the pollution of the neighboring cell in the **user-specified wind direction** by 1.

## Lower Level Overview
<p align="center">
<img src="https://github.com/user-attachments/assets/82247f37-d38e-4760-aafa-488784a5df82" \>
</p>
