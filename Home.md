Welcome to the Lab3Maze wiki!

The Maze is a zero player "game" created as a College Lab exercise.

The Maze is entirely console based.

The Brief required the use of '1' for a wall and '0' for the ground.
This has been changed to EASCII char 219 (a white block) for wall and space for ground
in order to aid visibility.

To begin with the maze is randomly generated, this can lead to some ground areas being inaccessible to the rest of the maze. The user therefore has the option to regenerate the maze.

![Decide if happy with maze](https://github.com/Jamhougin/Lab3Maze/blob/master/qwqkIoxEpe.png)

The user then decides if the plants that are generated in the maze can grow. 
This is done by entering 'y' for yes, any other char for no.
If plants are set to grow they have a 10% chance per vacant adjacent position of spawning 
new plant if they could not see a walker that turn.

![Choose plant growth](https://github.com/Jamhougin/Lab3Maze/blob/master/K9CmpRIORd.png)

The user iterates through the "turns" of the game by entering and char in the console.
If the user enters an 'x' the game ends.

![Maze view](https://github.com/Jamhougin/Lab3Maze/blob/master/MSsC6OD50n.png)

If all the plants are gone the game ends.

![All Plants are gone](https://github.com/Jamhougin/Lab3Maze/blob/master/TL2bfOv5K6.png)
