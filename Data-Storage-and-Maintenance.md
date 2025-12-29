# Overview

The **data storage and maintenance** phase prepares the simulation environment. Based on user input, it reads from a `config.txt` file and stores the values in a `Config` class object. From this, it locates and loads the `region.csv` file into a `Region` class object.

When the region is initialized, the city characteristics—such as population per cell, pollution, available workers, and goods—are all set to 0. Once the region is set up, the simulation phase can begin.

---
## High Level Visual Overview
<p align="center">
<img src="https://github.com/user-attachments/assets/a0f6ceff-0f4b-4627-9d3b-6479fa9c4745" />
</p>
---
## Data Objects and Functions

### Config Class

Holds configuration values:
- `string region`
- `int time`
- `int refreshRate`

Includes a default constructor, getters and setters, and is initialized via the `OpenConfig()` function.

---

### Region Class

Stores simulation data and city layout. Contains:
- A private 2D vector of `Cell` objects
- `int rows`
- `int cols`
- `int availableWorkers`
- `int availableGoods`

Provides:
- `GetRegion()` → returns the 2D vector by reference  
- `PrintRegion()` → displays the region’s contents in the terminal  
- Getters/setters, default constructor, and a parameterized constructor that accepts a 2D vector and dimensions.

---

### `void PrintRegion()`

Iterates through each `Cell` and prints its population.  
If a cell has a population of 0, it displays the cell’s type instead.

---

### Cell Class

Each cell stores:

- `char cellType`
- `int population`
- `int pollution`
- `bool canGrow`
- `int rowIndex`
- `int colIndex`
- `int happinessLevel`

Includes a default constructor, a parameterized constructor (accepting `cellType`), and standard getters/setters.

---

### `void OpenConfig()`

Responsible for setting up the `Config` object.  
- Prompts the user for a `config.txt` filename and checks if it is valid.
- Parses the file, extracting settings and attempting to load the `region.csv` file.
- Validates formatting of both files.
- On success, initializes the simulation’s `Region` and `Config` objects.
- On failure (invalid file or bad format), the program exits with an error.

---

### `vector<Cell*> FormatCells(Region& region)`

Groups the cells in this specific order:
1. Residential
2. Commercial
3. Industrial

This ordering ensures that **Commercial cells take precedence over Industrial** during the update phase. It is used during city updates to prioritize resource allocation and growth logic.

