# Table of Contents
1. [Useful Commands](#useful-commands)
2. [Adding Dialogue To Characters/Objects](#adding-dialogue)
3. [Ink Parser Overview](#ink-parser)

**NOTE:** DialogueSystem has been revamped. I have narrowed down its functionality to reduce confusion. You no longer have to set the dialogue box. There are only 2 dialogue boxes to choose from: main and phone.

<a id="useful-commands"></a>
## Useful Commands

The way the it works, code calls `DialogueSystem.begin_dialogue(...)`, and DialogueSystem calls the following functions defined in a class inheriting from `DialogueBoxProperties`. Both the phone and the main dialogue box inherit from `DialogueBoxProperties`. The DialogueSystem passes the information (the next line or choice) to the function, and the dialogue box class decides what to do with it. The DialogueSystem automatically handles situations involving conditional text or choices.

<img width="1110" height="469" alt="image" src="https://github.com/user-attachments/assets/283628ef-f73f-4965-ad4d-bd760b502553" />

| Command | Functionality
| ---- | ---- 
| DialogueSystem.begin_dialogue(`file : JSON`, `in_phone : bool = false`) -> `void` | Starts a dialogue from a JSON file, either in the phone or in the main dialogue box.
| DialogueSystem.make_choice(`choice : InkChoiceInfo`) -> `void` | Sets the new InkAddress (spot in the `InkTree`) and continues the dialogue sequence.
| DialogueSystem.to_phone(`chat_name : String`, `file : JSON`) -> `void` | Loads new text message dialogue onto the phone, prompting a phone notification to appear. The `chat_name` is the name of the `ChatResource` that you are loading the new dialogue onto. This gives the program access to the chat's assigned images and dialogue queue using `SaveSystem.get_phone_chat(...)`.

### InkChoiceInfo
| Property | Description
| ---- | ---- 
| text : `String` | The text of the choice (what the dialogue box typically displays.)
| jump : `String` | The address in the `InkTree` this choice will jump to if selected using `DialogueSystem.make_choice(...)`. This is parsed into an `InkAddress` by the Ink Parser. **ONE EXCEPTION:** if `jump` is an empty string, `text` is actually meant to be the flavor text for the choice.
| once_only : `bool` | Whether this choice disappears after you've already chosen it and the `InkTree` returns to the same address.
| id : `String` | Used to check with the `SaveSystem` whether this choice has already been viewed.

### InkLineInfo
| Property | Description
| ---- | ---- 
| speaker : `String` | Name of speaker. Dialogue boxes use this to look up the `CharacterResource` using SaveSystem.get_character(...) in order to access that character's image.
| text : `String` | The text to be displayed.

<a id="adding-dialogue"></a>
## Adding Dialogue to Characters and Objects

We add dialogue to things in the game using a `TalkingObjectResource`. The `Character` class inherits from `TalkingObjectResource`, and the `Interactable` class keeps a reference to a `TalkingObjectResource`.

### TalkingObjectResource
Set these properties in the inspector. Be very careful about creating a `JSONArray`: you have to save both the new element inside the array AND the key-value pair in the Dictionary. Otherwise, you will be confused as to why the data keeps deleting itself. Sorry, Godot doesn't allow nested types.
| Property | Description
| ---- | ---- 
| default_chats : `Dictionary[Globals.SCENES, JSON]` | A dictionary of default chats. You can set a default chat to play `Everywhere` or only in a specific room. If an object has a default chat for both `Everywhere` and the currently loaded room, the current room's default chat will take precedence.
| queue_chats : `Dictionary[Globals.SCENES, JSONArray]` | A dictionary of an array of one-off chats. Functions very similarly to above, except that it is a queue of chats that get deleted after being played. When interating with a talking object, it will check for queued chats first. If `queue_chats` is empty, the default chat will play instead (if there is one set.)

Use these commands to interact with a `TalkingObjectResource`.
| Command | Functionality
| ---- | ---- 
| TalkingObjectResource.start_chat() -> `void` | Plays the next dialogue available for this talking object (queue or default.)
| TalkingObjectResource.has_chats() -> `bool` | Returns `true` if there are any chats available for this character. This command is used to determine whether to show the character popup when the player gets close.

