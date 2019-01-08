Welcome to the Orc Meat wiki!

Engine specs:
---
* Store all entities in a single container(EntityList)
    * Suggested: HashMap
* Store a list of non-actables for things that are strictly graphics and have no gameplay effects
    * Examples: Dust cloud, Blood effect…
    * Suggested: Some sort of location based data structure, quaternion or some such nonsense
* Support entity lookup by UUID
* Store a list of actions(ActionList) that need to happen this step
    * Can be pushed to by entities
* Perform actions in ActionList, affecting individual or multiple entities
    * This means actions will need a function and a list of UUIDs to perform that function on
    * Examples:
        * Move entity self, may be implemented as apply force
        * Magic effect targeting multiple enemies
        * Create effect entity(Damage cone, arrow(maybe), magic visual effect, other visual effects…)
* Distance Categories to support multiple levels of AI as well as multiple levels of timing requirements
    * Closest will require per-frame updates. More distant categories may need less frequent updates
* Detect Collisions, add to list (CollisionList)
    * One option is to have a list of collidables defined for each entity, but that quickly becomes a chore as new entities are added
    * Another options is to list all collisions and have a no-op collision action for collisions we don’t care about
* Perform actions described for CollisionList entries
    * Can be done lots of ways, I suggest we have a table of actions describing each pair of colliding entities that has a function describing the action to be done after collision with each entity. This allows us to change the action of a collisions without having to view or update the collision list. 
* Support for swarm entities that consist of a list of entities and possible some special functions to be performed during action step
* Perform End of Life checks for all entities, delete/change(become non-actable, etc) as needed
* Determine what objects should be in the distance categories
    * Suggestion: Background thread


### Technical:
*	Entity and component lists
 	* This automatically requires some basic managers to handle lifespan
 	* Also requires memory management to be efficient
*	Some kind of rudimentary systems setup. 
	* Needs systems manager of some kind
*	Particle engine of some sort (probably existing library)
*	Background asynchronous thread
*	Save/load system for persistence
*	Parallax

### More general:
-	“Many” (<= 100) entities on screen at a time
-	Many potential abilities for player (i.e. components)
-	Destructible landscape (i.e. more entities)
-	Parallax (should be easy w/ SFML views)
-	Basic camera functionality: player tracking, dynamically shift based on movement or mouse position
-	Animations (SFML)
-	AI
-	Level generation (terrain, enemy placement, level transitions)
