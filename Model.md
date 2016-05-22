# Model
-------

```
CREATE TABLE `Model` (
	`vnum`			INTEGER PRIMARY KEY AUTOINCREMENT,
	`name`			TEXT,
	`keys`			TEXT,
	`description`	TEXT,
	`slot`			INTEGER,
	`flag`			INTEGER DEFAULT '0',
	`weight`		INTEGER,
	`price`			INTEGER,
	`condition`		INTEGER DEFAULT '100',
	`decay`			INTEGER DEFAULT '1',
	`material`		INTEGER DEFAULT '0',
	`type`			INTEGER,
	`function`		TEXT
);
```

### vnum
Indicates the virtual number of the model.

### name
It's a lowercase short string which represent the name of the object with its indefinite article. It's used by the server to compose messages.

### keys
Is the keyword that identifies the object in the commands (eg. 'backpack' will be used in 'take backpack').
If you want to put more than one name, just enter a space between a name and the other.

### description
It is the description of the object and is used when the object is watched.
It's composed of maximum 4 to 6 lines and each line is of up to 80 characters.

### slot
 - [1]  Head.
 - [2]  Torso.
 - [4]  Back.
 - [8]  Legs.
 - [16] Feet.
 - [32] Right Hand.
 - [64] Left Hand.

### flag
 - [1]  Static.
 - [2]  Invisible.
 - [4]  Unbreakable.
 - [8]  Not saleable.
 - [16] Two Hand

### weight
The wight of the object.

### price
The price of the object.

### condition
The maximum condition of the object.

### decay
The decay of the object every day.

### material
The material of which is composed the object.

### type
  1. Corpse
  2. Weapon
  3. Armor
  4. Shield
  5. Projectile
  6. Container
  7. Container of Liquids
  8. Tool
  9. Node
 10. Resource
 11. Seed
 12. Key
 13. Furniture
 14. Food
 15. Light
 16. Vehicle
 17. Pen
 18. Book
 19. Rope
 20. Trash
 21. Mechanism
 22. Currency

### function
#### Corpse

#### Weapon
 - [**1**] - Type of weapon:
    - (**1**)  - Pistol.
    - (**2**)  - Rifle.
    - (**3**)  - Shotgun.
    - (**4**)  - Heavy Weapon.
    - (**5**)  - Energy Pistol.
    - (**6**)  - Energy Rifle.
    - (**7**)  - Energy Heavy Weapon.
    - (**8**)  - Granade.
    - (**9**)  - Placed.
    - (**10**) - Bladed.
    - (**11**) - Blunt.
    - (**12**) - Thrown.
    - (**13**) - Unarmed.
 - [**2**] - Minimum damage.
 - [**3**] - Maximum damage.
 - [**4**] - Range.

#### Armor
 - [**1**] - Armor Size.
    - (**0**) - All.
    - (**1**) - Light.
    - (**2**) - Medium.
    - (**3**) - Heavy.
 - [**2**] - Damage absorption.
 - [**3**] - Allowed anatomy.

#### Shield
 - [**1**] - Shield Size.
    - (**1**) - Small.
    - (**2**) - Medium.
    - (**3**) - Heavy.
 - [**2**] - Parry chance.

#### Projectile
 - [**1**] - Damage bonus.
 - [**2**] - Range bonus.

#### Container
 - [**1**] - Maximum content weight.
 - [**2**] - Content Flag:
    - (**1**) - Can be closed.
    - (**2**) - Can be burgled.
    - (**4**) - Can see inside even if closed.
 - [**3**] - The vnum of the key which opens the container.
 - [**4**] - Lockpicking difficulty.

#### Container of Liquids
 - [**1**] - Maximum content weight.
 - [**2**] - Content Flag:
    - (**1**) - Poisoned.
    - (**2**) - Content never ends.
    - (**4**) - Container is destroyed once emptied.

#### Tool
 - [**1**] - Type of tool:
    - (**0**)   - No Tool Type.
    - (**1**)   - Pickaxe.
    - (**10**)  - Woodcutter's Axe.
    - (**11**)  - Saw.
    - (**12**)  - Precision Chisel.
    - (**20**)  - Hammer.
    - (**21**)  - Plane Chisel.
    - (**30**)  - Forge.
    - (**31**)  - Anvil.
    - (**32**)  - Blacksmith Hammer.
    - (**33**)  - Bellows.
    - (**34**)  - Crucible.
    - (**40**)  - Tinderbox.

#### Node
 - [**1**] - Type of node:
    - (**1**) - Mining.
    - (**2**) - Chopping.
 - [**2**] - The vnum of the item provided during the extraction.

#### Resource
 - [**1**] - Type of resource:
    - (**1**) - Coal.
    - (**2**) - Ore.
    - (**3**) - Bar.
    - (**4**) - Log.
    - (**5**) - Branch.
    - (**6**) - Tree.

#### Seed
 - [**1**] - Type of seed:
    - (**1**) - Tree.
    - (**2**) - Plant.

#### Key

#### Furniture

#### Food
 - [**1**] - Hours of feeding.
 - [**2**] - Food flag:
    - (**1**) - Poisoned.
    - (**1**) - Raw food.

#### Light
 - [**1**] - Maximum number of hours autonomy.
 - [**2**] - Recharging polocy:
    - (**0**) - Not rechargeable.
    - (**1**) - Rechargeable.

#### Veicle

#### Pen

#### Book
 - [**1**] - Maximum number of parchments.

#### Rope
 - [**1**] - The difficulty to untie.
 - [**2**] - Type of the rope:
    - (**0**) - Normal Rope.
    - (**1**) - Rope that cannot be untied.

#### Trash

#### Mechanism
 - [**1**] - Type of mechanism:
    - (**1**) - Door.
        - [**2**] - The vnum of the key which opens the door.
        - [**3**] - Lockpicking difficulty.
    - (**2**) - Lock.
        - [**2**] - The vnum of the key which opens the lock.
        - [**3**] - Lockpicking difficulty.
    - (**3**) - Picklock.
        - [**2**] - Efficency.
    - (**4**) - Lever.
        - [**2**] - Command (**1** : Pull, **2** : Press, **3** : Push, **4** : Rotate).
        - [**3**] - Vnum of the target.

#### Currency

----
Back to [Home](https://bitbucket.org/Shalander/radmud/wiki/Home).
