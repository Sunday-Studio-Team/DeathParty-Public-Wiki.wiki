# Table of Contents
1. [Overview](#overview)
2. [Inventory](#inventory)

<a id="overview"></a>
## Overview
`SaveSystem` stores and edits the variables found in `player_data.tres (res://Singletons/SaveSystem/player_data.tres)`. Functions can edit both Godot-declared variables and [Ink-affiliated variables.](https://github.com/PAPDR/SundayStudios-DeathParty/wiki/DialogueSystem-&-Ink#connecting-to-ink)

| Function | Return | Purpose
| ---- | ---- | ----
| save_data() | `void` | Overwrites data in `player_data.tres`.
| key_exists (key:String) | `bool` | Returns whether or not Ink variable has been defined.
| get_key (key:String) | variable | Returns variable value.
| set_key (key:String, value) | `void` | Set variable to value, with type checking.
| increment(key:String) | `void` | Increment variable (useful for health, money, etc.) Only for `int` type variables.
| decrement(key:String) | `void` | Decrement variable.
| add_item(item:String) | `void` | If item exists (declared in `possible_item`, see below), increase the item's count in the player's inventory.
| remove_item(item:String) | `bool` | Checks if item's count > 0. If not, returns `false`. Otherwise, subtracts 1 from inventory item count and returns `true`.
| item_count(item:String) | `int` | Returns item count in inventory.

<a id="inventory"></a>
## Inventory
The player's inventory is managed through the SaveSystem singleton.
The possible items in the game are listed in `player_data.tres`. To add or remove items from the game, edit this list.

![github_exmaple_pic](https://github.com/user-attachments/assets/42d77812-603c-4e63-88c8-718581e28738)

To edit the player's inventory, SaveSystem provides the following functions:

| Function | Return | Purpose
| ---- | ---- | ----
| add_item(item:String) | void | If item exists, increase the item's count in the player's inventory.
| remove_item(item:String) | void or String | Checks if item's count > 0. If not, returns "You don't have any more " + item + "s!". Otherwise, subtracts 1 from inventory item count and returns nil.
| item_count(item:String) | int | Returns item count in inventory.

Any time an item is added or removed from the player's inventory, SaveSystem emits signal `inventory_changed` with the arguments `"add"`/`"remove"` and the name of the item being added or removed.

Sample callback function for updating a GUI on item added/removed event:
```
func on_inventory_change(action:String, item:String):
	var itemCount = SaveSystem.item_count(item)
	if action == "remove" and itemCount == 0:
		<gui node representing this item>.queue_free()
		return
	elif action == "add" and itemCount == 1:
		<code to instantiate new child gui node for this item>
	update_gui(item, itemCount) #updates GUI to reflect current item count

func _ready() -> void:
	SaveSystem.inventory_changed.connect(on_inventory_change)
```
