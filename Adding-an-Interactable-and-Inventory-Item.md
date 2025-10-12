Adding an interactable to become an inventory item is a two step process. First, you must add an interactable with dialog, then you must add an inventory 

# Adding an interactable

- Add a dialog for your item into `Assets/InkFiles`
  - Make sure your dialog has the command `/give_item "your item name"` if you want it to add to the inventory
  - You are supposed to use [inky](https://www.inklestudios.com/ink/) to make these, but if you want a raw JSON for a simple dialog, see [below](#temporary-dialog)
- Create an interactable in `/Assets/props/` (or your room's folder)
  - You can just copy the contents of an existing interactable (eg. `/Assets/props/wallet_and_id.tsc`)
  - The root can either be a subscene of your model, or your model as a child
  - The root must have `interactable.gd`.
  - Must have an instance of `Entities/interaction_detector.tscn`
  - Must have an instance of `Common/popup ui/object_interact_popup.tscn` under it (you can move it)
- Add a talking object resource to `Singletons/SaveSystem/DefaultResources/TalkingObjectResources/`. This connects the `interactable.gd` with the dialog.
  - Add a unique name to it. This must match the "your item name" in the dialog system.
  - Add a new Key/Value pair to the queue chats with the key being the room your interactable is in
  - Set the value of the Key/Value pair to a new JSON Array
  - Add two elements to the JSON array (not sure if you need two. Is it null terminated?)
  - Make the first element your dialog

# Adding an Inventory Item

- Add an inventory item scene to `/Assets/props/inventory_items`. Make sure it faces positive `z`
- Add an InventoryItemResource to `Singletones/SaveSystem/DefaultResources/InventoryItemResources`
  - Add a description
  - Make sure this has the same name as the talking object resource
  - Set the scale and position experimentally
    - You can collect the item and use the remote scene tree to change the x and z positions of the inventory item
  - Set the Model to the inventory item scene you created

# Temporary dialog

You can use this as a temporary dialog so you don't need to install inky.

```
{
	"inkVersion": 21.0,
	"root": [
		[
			"^[Olivia]TEMP DIALOG",
			"\n",
			"^/give_item \"Glove\"",
			"\n",
			"end",
			[
				"done",
				{
					"#f": 5.0,
					"#n": "g-0"
				}
			],
			null
		],
		"done",
		{
			"#f": 1.0
		}
	],
	"listDefs": {

	}
}
```