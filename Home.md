Welcome to the Orc Meat wiki!

Engine specs:
---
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
