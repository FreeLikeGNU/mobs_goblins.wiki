Welcome to the mobs_goblins wiki!

# Goblins
## Existing Goblins:
* Cobble Goblin
 * spawns near group:stone and converts stone to mossycobble
 * Non-aggressive unless punched
 * TODO: digs out dungeon rooms and paths

* Coal Goblin
 * Non-aggressive unless punched
 * spawns near coal ore 
 * steals torch nods from caves 
 * TODO: Mine coal exposed to air 

* Iron Goblin
 * Non-aggressive unless punched
 * spawns near iron ore
 * TODO: Mine iron exposed to air 

* Gold Goblin
 * Non-aggressive unless punched
 * spawns near gold ore and mossycobble
 * TODO: Mine gold exposed to air

* Diamond Goblin
 * spawns near diamond ore and mossycobble
 * aggressive, will attack if nearby

* Goblin King
 * spawns near mossycobble
 * aggressive, will attack if nearby
 * TODO spawn only in area with glowing fungus

## Planned Goblins:
* TNT Goblin
 * converts coal nodes to TNT

* Berzerker Goblin
 * ignites TNT nodes

* Fungal Goblin
 * grows glowing fungus on mossycobble

## Other TODO tasks:
* cleanup codebase, parametric spawning/attributes of goblins
 * currently the goblins lua is large and cludgy.  Idealy there will be one mobs_goblins:goblin mob registered, but it will take on appearance and attributes based on environmental factors where it is spawned.
 * a goblin_type parameter needs to be implemented 
* goblin related creatures and flora
 * goblins that are comfortable (near a fair amount of mossycobble, well underground -50 or so) should cultivate foods that goblins like, mushrooms, molepigs, beefworms.   
 * There should be some pesky creatures such as large spiders, large cave rats, werechickens etc.
* goblin waterways/sewers underground
* better sounds
 * current pig sounds for goblins are sad.  Adventuretest game has good soundfx for goblins :smile: 
* model and animation improvements
 * Current model is ok, but stands a bit to straight
 * Model should be made for armor texture application
 * Animation could be more goblin like (sulking, shifty, sniffing about, sneaking, goblin dancings etc) and less player-like
* rework texture maps
 * I've run out of space using the current texture map based on player.  A refactor and larger texturemap may be needed.
* goblin armor and wielding
 * duh!  goblins should be able to have some kind of rudimentary armor and weapons shown as they appear. Also wield tools during construction.
* goblins acting as groups
 * goblins should call for backup, run from player to goblin groups for ambush, build out lairs etc...
* goblins creating traps 
 * nasty things triggered only by player (short drops, explosives, sprung spikes, etc)
* goblins stealing things from players that are snuck up upon.
 * some goblins should be good at staying behind the player and attempt to steal something (there should be some way to clue players that this is about to happen)
