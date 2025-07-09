# Overview
The data storage and maintenance section deals with setting the stage for the simulation. From user input, it will read in the config.txt file and store that data in a Config class object. From that Config object, the region.csv file will be read into a Region class object.

The initial city characteristics of population in each cell, pollution, amount of workers, and amount of goods are set to 0 upon reading the region.csv file. After doing this, the simulation phase is ready to begin.

## Data Objects and Functions
### Config Class
The Config class will hold string region, int time, and int refreshRate that will be used later on in the simulation phase. The class has a default constructor, getters and setters, and the data is set by the OpenConfig function. 

### Region Class
The region class contains 5 private variable members: a 2D Cell vector region, int rows, cols, availableWorkers, and availableGoods.  It has the GetRegion function that returns the 2D vector passed by reference, getters/setters for the private variable members, a default constructor and a parameterized constructor that takes a 2D input vector int rows/cols, and a PrintRegion function that outputs the reason to the terminal.

### PrintRegion()
Goes through each Cell and outputs its population to the screen.
If the population is 0 it will just output the type of Cell it is.

### Cell Class
The cell class contains 7 private variable members: char cellType, int population, int pollution, bool canGrow, int rowIndex, int colIndex, and int happinessLevel. They all have getters and setters as well as a default constructor and a parameterized constructor that takes in the celltType.

### void OpenConfig()
Responsible for setting up the Config class. Prompts user for a config.txt file name that is checked if valid, reads the data from the file, and stored in the Config class object. It then sparses the config.txt file, and attempts to open the region.csv file. If can’t open, the program will end, if the region.csv file is formatted incorrectly, the program will end. Checks all other data members of the simulation to see if formatted correctly then stores them all in a Region class object or a Simulation class object. 

### vector<Cell*> FormatCells(region& region)
This function will group Residential, Commercial, and Industrial cells, in that order. This is done such that Commercial Cells take precedence over Industrial Cells when UpdateCity is running.
This function will group Residential, Commercial, and Industrial cells, in that order. This is done such that Commercial Cells take precedence over Industrial Cells when UpdateCity is running.