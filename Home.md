Welcome to the astroswab wiki!

# TODO
* Level struct? - background, music, more..?
* Limit swabby to screen borders
* Fix swabby sprite aligned to left border when looking left (hitbox relevant)
* Screen shake when spinner hits groundapproach?
* Fix random-seed so that it is based on user input, i.e. title screen.

# DONE
* Initialize all game objects from table.
* Re-organize library structure, split up into themes? (game states)
* Eliminate redundancy in level init (game objects)
* DRY in collision detection (bullets vs. everything). > one collision handler, then pointers to objects to load in IY
* Optimize batch collision to only process active objects?
* Optimize collision detection


#Notes:
Collision detection takes 5 lines per object.
* Reconsider game object getter/setter 
