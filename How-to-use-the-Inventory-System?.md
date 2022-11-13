The game features an inventory system that should be pretty simple to use, however, it is necessary to explain how it works!   
The inventory system is in its early "prototype" stage and can still change, and every change will be documented in this guide.

## Description

### Inventory

Technically, the inventory is represented as a simple class wrapping a list, and methods to add/remove items from this list. The player holds an instance to the Inventory, as well as to the inventory UI. For the player to be able to grab and store item, two scripts must be added to it.
- **PlayerInventory script:** instantiate an inventory object and hold a reference to the UI of the Inventory. Link the inventory instance with the UI, and respond to player input when trying to open/close the inventory or when dropping an item.
- **ItemCollector script:** very simple script can be attached to any GameObject in the game that needs to be able to grab items from the ground. The GameObject needs a trigger collider. The script only collides with items implementing the **ICollectable** interface.

### Item

The inventory comes with the concept of **Item**. An item is any collectable object in the game that can be stored in an inventory and then used or consumed. An item can have different usage, and there are different categories of items.
- **Weapon:** items of the weapon category are, as suggested by their name, weapon used by the player to attack enemies (a sword, a bow, ...)
- **Consumable:** a consumable item is an object that can be consumed by the player, giving different effects like restoring health, speed boost, etc. The consumable behaviour can be implemented differently depending on the type of consumable.

Technically, an item in Unity is represented by a ScriptableObject. You can create two types of ScriptableObject items, weapon or consumable. These two SO will then contains the data of an item (like its name, icon, if it is stackable, the number of damage it can make if a weapon, etc.).

Each item in the game is assigned a script that inherits from one of the two **Item** abstract classes: **WeaponItem** and **ConsumableItem**. The script is chosen according to the usage of the item, and some virtual or abstract methods have to be implemented to give the item certain behaviours.

## How to use it?

### Creating the Inventory
1. The player must be assigned these two scripts: **PlayerInventory** and **ItemCollector**.  
![image](https://user-images.githubusercontent.com/26287270/201541626-2ff10cf3-0107-4776-94b6-a500df0eaeec.png)
2. You must assign the UIInventory GameObject (which is a prefab that has to be dropped into the Scene) to the **InventoryUI** property of the **PlayerInventory** script.
3. Be sure to give the player a RigidBody, which is needed to trigger the collision with GameObjects (the rigid body can be kinematic, static or dynamic, it does not matter)

### Creating an item