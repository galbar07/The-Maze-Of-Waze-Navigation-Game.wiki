# game_manager.java

### This class manage the behavior of the robots both in manual mode and in auto mode.

# Methods:
## locate_robots_manual()
```
locate the robots in manual mode by the user decision
```

## move_robots_manual()
```
Moves the robots in manual mode by the choice of the user
```
## move_robots_Auto()
```
Moves each of the robots along the edge, 
in case the robot is on a node the next destination (next edge) is chosen.
```
## locate_robots_auto()
```
this function places the first robot on the src node of the edge
which has the fruit with the biggest value, the second robot on the src
node of the edge which has the fruit with the second max value etc.
```

