# Commands
----------
Here is the list of implemented commands.

### Players Commands
```
# General
	save			Save character into the database.
	quit			Leave the game.
	who				List all the character online.
	set				Set some character texts(eg. descr).
	stop			Stop the current character action.
	look			Look at something or someone.
	help			Show the list of commands or show help for a given command.
	prompt			Modify your prompt.
	time			Give the current day phase.
	stand			Make the player stand.
	crouch			The player crouches down himself, it's a good stance for hiding.
	sit				The player sits down, ideal for a quick break.
	prone			The player starts prone, a perfect position to shoot long distance.
	rest			The player lies down and begin to rest.
	statistics		Show player statistics.
	rent			Allow player to rent and disconnect.
	skills			Shows the playes abilities and their level.
	server			Shows the server statistics.
# Inventory and Equipment
	take			Take something from the ground or from a container.
	drop			Drop an object.
	give			Give an object to someone.
	equipments		List all the items you are wearing.
	wield			Wield a weapon, a shield or maybe a tool.
	wear			Puts on a piece of equipment.
	remove			Remove a weared or wielded item.
	inventory		Show character's inventory.
	organize		Order the room.
	open			Open a door in a given direction.
	close			Close a door in a given direction.
	put				Put something inside a container.
# Comunication
	say				Talk to people in the current room.
	whisper			Whisper secretly to a single character.
	emote			Execute and emote.
	bug				Report a bug, your character's name, location and date will be saved.
	idea			Send an idea, try to be as clear as possible.
	typo			Report a typo.
# Gathering
	mine			Gather some metal.
	chop			Gather some wood branches.
# Crafting
	read			Read a book.
# Combat
	kill			Engage in combat the desired target.
```

### Gods Commands
```
# General
	shutdown		Shut the MUD down.
	goto			Go to another room.
	hurt			Hurt the desired target.
	invisibility	Became invisible.
	visible			Return visible.
# Interaction with Players
	transfer		Transfer another character here, or to another room.
	sflag			Sets a flag for a character.
	cflag			Remove a flag from a character.
	modskill		Modify the value of the player skill.
	modattribute	Modify the value of the player attribute.
# Item's Model
	lmodel			List all the models for the items.
	imodel			List all the information about a model.
# Items
	citem			Generate a new item.
	litem			List all the items.
	gitem			Materialize the desired object.
	ditem			Destroy the desired object.
# Areas
	larea			List all the areas.
	iarea			Show the informations about a specific area.
# Rooms
	lroom			List all the rooms.
	iroom			Show the informations about a specific room.
	croom			Create a room in the given direction.
	droom			Delete the room in the given direction.
	eroom			Change room values.
# Mobiles
	lmobile			List all the mobiles.
	imobile			Get information about a mobile.
	kmobile			Kill the desired mobile, in the same room.
	rmobile			Reload the lua script for the target mobile, in the same room.
```

----
Back to [Home](https://bitbucket.org/Shalander/radmud/wiki/Home).