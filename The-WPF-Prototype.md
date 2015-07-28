## The WPF Prototype

I used the WPF prototype to confirm the result of the Ant Colonization Algorithm (ACO). There is no fancy UI, just the bare minimum to setup ACO and show the results. The main window is split up into two sections: the left hand side allows configuring the system and the right hand side shows the survey lines.

**The left hand side contains:**
* A control panel to start and stop the ACO computing.
* A settings panel to change the minimum turn radius and allowed turns.
* A history panel showing the found solutions and statistics.
* A pheromones panel showing min, max and average values including a grey scale image.

**The right hand side contains:**
* A kind of ‘map’ showing the lines to be surveyed and the racetracks to get from one line to the next. The ‘map’ will be updated whenever a new best trail/path is found. 

![NotStarted](https://github.com/tschroedter/Selkie/blob/master/Images/WPF%20-%20Prototype/45%20Degree%20Lines/WPF%20-%20Not%20Started.png?raw=true)

### Both turns allowed

The image below shows the result for a set of lines which are 60 points apart on a 45 degree angle using the default setting (turn radius 60 points and both turns allowed). 
* The green highlighted node indicates the start point of the track. 
* The red highlighted node indicates the end point of the track. 

![Finished Both 60](https://github.com/tschroedter/Selkie/blob/master/Images/WPF%20-%20Prototype/45%20Degree%20Lines/WPF%20-%20Finished%20-%20Turnradius%2060%20Allowed%20Turns%20Both.png?raw=true)

 The history table shows Iteration, length, delta, delta %, type and trail:
* Iteration is the number of iterations used to find the track.
* Length is the calculated length of the track from start to end including racetracks.
* Delta relative to the first found track.
* Delta in percent relative to the first found track.
* Type is the ant type which found the track.
* Trail is a list of nodes defining the order in which the survey lines should be traveled.

### Only port turns allowed

The image below shows the result for the same turn radius but with only port turns allowed.

![Only Port]( https://github.com/tschroedter/Selkie/blob/master/Images/WPF%20-%20Prototype/45%20Degree%20Lines/WPF%20-%20Finished%20-%20Turnradius%2060%20Allowed%20Turns%20Port.png?raw=true)

### Only starboard turns allowed

The image below shows the result for the same turn radius but with only starport turns allowed.

![Only Starboard](https://github.com/tschroedter/Selkie/blob/master/Images/WPF%20-%20Prototype/45%20Degree%20Lines/WPF%20-%20Finished%20-%20Turnradius%2060%20Allowed%20Turns%20StarPort.png?raw=true)

### Changing the turn radius

The image below shows the result for a turn radius of 120 (double than before) and both turns allowed.

![Turn Radius 120 Both](https://github.com/tschroedter/Selkie/blob/master/Images/WPF%20-%20Prototype/45%20Degree%20Lines/WPF%20-%20Finished%20-%20Turnradius%20120%20Allowed%20Turns%20Both.png?raw=true)

### Using a grid of lines

The image below shows the result for a grid of lines with the default values.

![Cross Parallel Lines](https://github.com/tschroedter/Selkie/blob/master/Images/WPF%20-%20Prototype/Cross%20Parallel%20Lines/Grid%20With%2010%20Lines.png?raw=true)

The image below shows the result for a grid of lines with:
* the a turn radius of 60 points
* the lines are 30 points apart
* both turns allowed

![Parallel Lines - Both Turns Enabled](https://github.com/tschroedter/Selkie/blob/master/Images/WPF%20-%20Prototype/Cross%20Parallel%20Lines/Lines%20-%20Parallel%20-%2060%20Turnradius%20-%20Both.png)

The image below shows the result for a grid of lines with:
* the a turn radius of 60 points
* the lines are 30 points apart
* only port turn allowed

![Parallel Lines - Only port turn allowed](https://github.com/tschroedter/Selkie/blob/master/Images/WPF%20-%20Prototype/Cross%20Parallel%20Lines/Lines%20-%20Parallel%20-%2060%20Turnradius%20-%20Port.png)

The image below shows the result for a grid of lines with:
* the a turn radius of 60 points
* the lines are 30 points apart
* only starboard turn allowed

![Parallel Lines - Only starboard turn allowed](https://github.com/tschroedter/Selkie/blob/master/Images/WPF%20-%20Prototype/Cross%20Parallel%20Lines/Lines%20-%20Parallel%20-%2060%20Turnradius%20-%20Starboard.png)

The image below shows the result for a grid of lines with:
* the a turn radius of 90 points
* the lines are 30 points apart
* both turns allowed

![Parallel Lines - Both Turns Enabled](https://github.com/tschroedter/Selkie/blob/master/Images/WPF%20-%20Prototype/Cross%20Parallel%20Lines/Lines%20-%20Parallel%20-%2090%20Turnradius%20-%20Both.png)