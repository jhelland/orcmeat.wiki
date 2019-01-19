Entity Classes will implement the following functions 
* Plan
* Act
* Collide
* Draw

Entity Class will have the following public variable:
* Physics Object

# Plan
The plan function plans out the entities next action step, looking at the locations of surrounding entities and using that information to decide on actions. The plan function parameters includes a link to the game_state to support entity lookup.

# Act
The act phase will change variables that are publicly visible and make changes to the game state. Public variables include position. Game state changes will include spawning new entities like sword-swing hit boxes or magic effects. 

# Collide
The Collide function will receive the entity ID they collided with as a parameter, this ID will allow the entity to look at the physics object of the collided entity to determine an appropriate response. An entity may collide with any number of entities during a game iteration.

# Draw
The draw function will render the entity on screen. This function also handles any animations that need to be played by the entity. 

