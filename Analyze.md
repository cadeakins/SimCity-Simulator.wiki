# Overview

The **analyze phase** lets the user view the final state of the city after the simulation completes. It provides summary statistics such as total population, pollution levels, and residential happiness.

Upon running `RunAnalytics()`, a menu is displayed that allows users to:
- Analyze a specific rectangular area of the city
- View overall statistics
- Exit the program

This phase is implemented using a `while` loop and a `switch` statement that keeps prompting the user until they choose to exit.

All functionality is defined in `Analyze.cpp`.

---
## High Level Visual Overview
<p align="center">

<img src="https://github.com/user-attachments/assets/db287b82-e796-469e-9426-fae22938b413" />
</p>
---
## Data Objects and Functions

### Analytics Struct

Stores simulation summary data:
- `int residentialPopulation`
- `int commercialPopulation`
- `int industrialPopulation`
- `int residentialPollution`
- `int commercialPollution`
- `int industrialPollution`
- `int residentialHappiness`
- `int numOfResidential`

Used to store results when analyzing a rectangular area of the region.

---

### Coords Struct

Contains three `Point` objects:
- `topLeft`
- `topRight`
- `botLeft`

Used in `AnalyzeArea()` to define the rectangular section selected by the user.

---

### Point Struct

Defines a coordinate with:
- `int row`
- `int col`

Used inside the `Coords` struct and directly provided by the user to specify analysis boundaries.

---

### `void RunAnalytics(Region region)`

- Displays a final city summary with a menu.
- Implements a `switch` case for:
  - **Analyze Area** → Prompts for rectangular coordinates, validates the area, and outputs stats.
  - **Quit** → Exits the program.

This loop continues until the user selects **Quit**.

---

### `Analytics AnalyzeArea(Region& region, Coords coords)`

- Accepts a `Coords` object defining a rectangular region.
- Iterates over each `Cell` in the area.
- Calculates:
  - Population and pollution levels for each cell type
  - Average happiness for residential cells

Returns an `Analytics` struct with all the computed results.

---

### `bool CheckValidArea(Region& region, Coords coords)`

- Verifies that the rectangular area defined by `Coords` is within region bounds.
- Returns `true` if valid, otherwise `false`.

