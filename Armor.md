# Armor
-------
Use armors is the common way in RadMud to defend yourself, a way to reduce the damage that you receive. There are a lot of different armors and each one can be manufactured using different combinations of materials.
The most important attributes which may concern the armors are the following:

 * Item **Slot**.
 * Item **Weight**.
 * Item **Material**.
 * Armor **Size**.
 * Armor **Damage Absorption**.
 * Armor **Allowed Anatomies**.

#### **Item Slot**
The Item Slot determines the position where the armor can be worn.

#### **Item Weight**
The Item Weight determines the starting weight of the item.

#### **Item Material**
The Item Material determines the material of which the item is made. The item change it's values based on two columns of the material table.
 * The material's **Lightness** is added to the original weight of the item.
 * The material's **Hardness** is added as percentage value to the original damage absorption of the item.

#### **Armor Size**
The Item Weight determines the dimension of the item. This information could be used to narrow the number of players which are allowed to use the armor.

#### **Damage Absorption**
The Damage Absorption determine how much the incoming damage is reduced.

#### **Allowed Anatomies**
The Allowed Anatomies determine which race is allowed to use the armor.

----
Back to [Home](https://bitbucket.org/Shalander/radmud/wiki/Home).
