# robot_algo.java

### This class holds the algorithams of which the robot find his best way to navagiate through the graph 

## ArrayList<Robot>getRobots(int robot_size)
```
initialized list of robots to be null by using the Robot class
```

##  ArrayList<Fruit_c> get_fruits(game_service game)
```
 initialized list of fruits in order of value
```
##List <node_data> nextNode
```
This method gives me back my path to the fruit i desire 
basically it goes to the most expensive that avalible each time
and every 5 milisecond he chooses the best node to go to.
```
##int bestNode(int src)
```
Find the best node to go to which can benift me the most
```
## List<node_data> nextNodemanual(int src,int dest,List<node_data>list_to_go_through)
```
compute the best way to go to the fruit the user wants
```
## game_service get_game()
```
return this game
```

## ArrayList<Robot> get_inner_robots()
```
Return array list of robots playing the game
```
## ArrayList<Fruit_c> get_inner_fruit()
```
Return array list of fruits in the game
```
## ArrayList<Fruit_c> update_inner_fruit()
```
update the fruit list based on the fruit location in current time
```


