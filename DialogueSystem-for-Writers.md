# Table of Contents
1. [Characters](#characters)
2. [Custom Commands in Ink](#custom-commands)
3. [Variables and Conditionals](#variables-conditionals)
4. [More Examples](#more-examples)

Hi writers! You will be using Ink and exporting your files as `.json`. Here is a guide to all the commands and ways to control the game flow!

<a id="characters"></a>
## Characters

Use `[<name (case-sensitive)>] <text>` to designate a speaker.

![image](https://github.com/user-attachments/assets/cce9f776-7333-46d7-9094-80700a6734a2)

These will automatically link to ingame files that store the character's properties (such as their text color or their images.) Make sure the name is correct!

<a id="custom-commands"></a>
## Custom Commands in Ink

Remember: almost everything is case-sensitive! These commands access files in the game, so make sure to get the spelling and casing correct. (Of course we will add any files that you need, so if you're not sure if something exists in the game yet, just put it anyway and I'll add it as a file when it errors.)

Also, if an input requires **multiple words**, wrap it in **double quotes (")**. Example: /give_task "Multi Word Task Name"

| Command | Functionality
| ---- | ---- 
| /give_item [item name] | Gives the player 1x item (if it is a valid item.)
| /remove_item [item name] | Removes 1x item from the player (sets `remove_item_flag` to `false` if the player did not have enough items, and `true` if they did)
| /has_item [item name] | Checks that the player has at least 1x item. Sets `has_item_flag` to `false` if not, and `true` if so.
| /has_item [item name] [variable name] | Same thing as /has_item [item name], but automatically stores the result in your custom variable.
| /give_task [task name] | Assigns task called <task name>. The task will have been pre-registered with all its properties ingame.
| /complete_task [task name] | Marks task called <task name> complete.
| /load_chat [character name] [json file name] | Add your dialogue's json file to the character's queue. When the player clicks on the character, the first chat in the character's queue will play. Use this to add dialogues that only occur after a certain point in the game.
| /load_phone_chat [phone conversation name] [json file name] | Same as above, but for text message conversations. The phone conversation name might be the character's name ("Jack"), or a group chat name (such as "Caleb, Nora, You".)
| /die_roll [stat name] [difficulty (easy, medium, hard)] | Rolls a 20-sided die, adds the player's stat and sets `die_roll_flag` to `true` or `false` depending on if the player passed the roll. Currently, difficulty "hard" requires a 17, "medium" a 13, and "easy" a 10.

<a id="variables-conditionals"></a>
## Variables and Conditionals
You will use variables and conditionals to decide how you branch your story. **You can access and edit both your own Ink-created variables and variables from the rest of the game, such as the time or player stats.**

You can access ingame variables by declaring them (case-sensitive) at the top of your Ink file. Declaring them the first time won't change their value in game; it will just give you access to their value. Performing a separate operation, however, will.

The second operation would set the time ingame to midnight:

![image](https://github.com/user-attachments/assets/443dcf10-dc1c-42d9-9355-d5d1021ffe62)

The following increases the time by **5 hours:**

![image](https://github.com/user-attachments/assets/32ab025d-e726-405a-9c12-4713a61ea679)

A 5-minute increase would be a decimal-- 5/60 = .08333333 (but the code rounds down so make it 0.09 instead)

You can use this to check player stats; for example, this will only show the first option if the player's intelligence is greater than 13:

![image](https://github.com/user-attachments/assets/92abb0cc-5764-417b-8371-6d1fcbc0afba)

In the future I will probably make a command to roll a die and add the player's stats.

If you want to check that the player has the Key before moving on:

![image](https://github.com/user-attachments/assets/774b7b19-10d8-414b-9b2c-208e6566daaa)

The above Ink commands each set a `_flag` variable that you can check for a true/false result after you run them!

<a id="more-examples"></a>
## More Examples

### /has_item

<img width="553" height="105" alt="image" src="https://github.com/user-attachments/assets/d87ae53c-d75c-4493-bca7-79b3efc14246" />

### /has_item (saving results separately)

<img width="651" height="82" alt="image" src="https://github.com/user-attachments/assets/89e7335c-c04c-4004-9ec1-3440ad32efe2" />

**You can now use /has_item [item name] [variable name] to automatically save the result in a separate declared variable.

### /load_chat, /load_phone_chat, /give_item, /has_item, /die_roll, /give_task

<img width="749" height="230" alt="image" src="https://github.com/user-attachments/assets/b3e1057a-cf3e-4a61-9b00-a5920d935387" />

