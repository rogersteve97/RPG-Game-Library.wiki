# Player(to make a player)-derived from character

## constructor(name, description, maxHealth, health, toHit, dmg, ac)
### *dmg is damage
### *ac is armor class
### *all are optional arguments accept name

## variables:
### weapons-the weapons the player can hold
### mainHand-holds a weapon object
### offHand-holds a weapon object if weapon in main hand is one handed and the object in this hand is also.

## functions:
### get and set mainHand() and offHand()
### getWeapons(weapon[])- returns an array in the given address of an array
### printInventory()-prints the inventory of the character to the console
### addInventory(item)-adds an item to the inventory
### removeInventory(item)-if the item is in the character's inventory it is removed
### attack(object)-recieves the addres of the object and that object is attacked
### a()-to fullfill the virtual needs of the base class(don't worry about it)