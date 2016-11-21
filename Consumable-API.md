# consumable(derived from item(gets all items variables and functions)):
## constructor(name, description, value, change)
*all optional

## variables:
### change-used to indicate the amount of change wanted to be done to a character(eg. adding 5 to health)

## functions:
### get and set for the change variable
### use(&target, type)-this takes in a target presented as an address and a type(eg.potion.use(&player, "health");) the type option is any of the character variables