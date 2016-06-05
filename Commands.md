Here is the list of implemented commands.

## Player Commands
#### General
```
save       Save character into the database.
quit       Leave the game.
who        List all the character online.
set        Set some character texts(eg. descr).
stop       Stop the current character action.
look       Look at something or someone.
help       Show the list of commands or show help for a given command.
prompt     Modify your prompt.
time       Give the current day phase.
stand      Make the player stand.
crouch     The player crouches down himself, it's a good stance for hiding.
sit        The player sits down, ideal for a quick break.
prone      The player starts prone, a perfect position to shoot long distance.
rest       The player lies down and begin to rest.
statistics Show player statistics.
rent       Allow player to rent and disconnect.
skills     Shows the playes abilities and their level.
server     Shows the server statistics.
travel     Allow the character to travel between areas.
```

#### Inventory and Equipment
```
take       Take something from the ground or from a container.
drop       Drop an object.
give       Give an object to someone.
equipments List all the items you are wearing.
wield      Wield a weapon, a shield or maybe a tool.
wear       Puts on a piece of equipment.
remove     Remove a weared or wielded item.
inventory  Show character's inventory.
organize   Order the room.
open       Open a door in a given direction.
close      Close a door in a given direction.
put        Put something inside a container.
drink      Drink from a container of liquids.
fill       Fill a container of liquids from a source of liquid.
pour       Pour the content of the container into another one or on the ground.
```

#### Comunication
```
say     Talk to people in the current room.
whisper Whisper secretly to a single character.
emote   Execute and emote.
bug     Report a bug, your character's name, location and date will be saved.
idea    Send an idea, try to be as clear as possible.
typo    Report a typo.
```

#### Crafting
```
build       Build something.
deconstruct Deconstruct a building.
read        Read an inscription from an item.
```

#### Combat
```
kill Engage in combat the desired target.
flee Try to flee from combat.
```

## God Commands
#### General
```
shutdown     Shut the MUD down.
goto         Go to another room.
hurt         Hurt the desired target.
invisibility Became invisible.
visible      Return visible.
```

#### Interaction with Players
```
pinfo        Return all the information concerning a player.
transfer     Transfer another character here, or to another room.
sflag        Sets a flag for a character.
cflag        Remove a flag from a character.
modskill     Modify the value of the player skill.
modattribute Modify the value of the player attribute.
```

#### Models
```
imodel List all the information about a model.
```

#### Items
```
iitem Show information about an item.
citem Create a new item, if not set the quality will be Normal.
ditem Destroy the desired object.
gitem Materialize the desired object.
```

#### Areas
```
iarea Show the informations about a specific area.
```

#### Rooms
```
iroom Show the informations about a specific room.
croom Create a room in the given direction.
droom Delete the room in the given direction.
eroom Change room values.
```

#### Mobiles
```    
imobile   Get information about a mobile.
kmobile   Kill the desired mobile, in the same room.
rmobile   Reload the lua script for the target mobile, in the same room.
mobilelog Given a mobile id, it returns the curresponding mobile log.
```

#### Materials
```
imaterial Show the informations about a specific material.
```

#### Liquids
```
iliquid Show the informations about a specific liquid.
cliquid Materialize some liquid sinde a container.
```

#### Productions
```
iproduction Provide all the information regarding the given production.
```

#### Profession
```
iprofession Provide all the information regarding the given profession.
```

#### Lists
```
lmodel      List all the models for the items.
litem       List all the items.
lmobile     List all the mobiles.
lplayer     List all the players.
larea       List all the areas.
lroom       List all the rooms.
lrace       List all the races.
lfaction    List all the factions.
lskill      List all the skills.
lwriting    List all the writings.
lcorpse     List all the corpses.
lcontinent  List all the continents.
lmaterial   List all the materials.
lprofession List all the professions.
lproduction List all the productions.
lliquid     List all the liquids.
lbuild      List all the buildings.
```

----
Back to [Home](https://github.com/Galfurian/RadMud/wiki/Home).