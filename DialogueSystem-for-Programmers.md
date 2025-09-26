# Table of Contents
1. [Useful Commands](#useful-commands)
2. [Adding Dialogue To Characters/Objects](#adding-dialogue)
3. [Common Errors/Issues](#common-issues)
4. [Ink Parser Overview](#ink-parser)
    1. [Ink JSON Structure](#ink-json-struct)
    2. [Ink Parser Data Structures](#ink-parser-struct)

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
| jump : `String` | The address in the `InkTree` this choice will jump to if selected using `DialogueSystem.make_choice(...)`. This is parsed into an `InkAddress` by the Ink Parser. **ONE EXCEPTION:** if `jump` is an empty string, `text` is actually meant to be the [flavor text for the choice](https://github.com/Sunday-Studio-Team/DeathParty-Public-Wiki/wiki/DialogueSystem-for-Writers#choice-flavor-text).
| once_only : `bool` | Whether this choice disappears after you've already chosen it and the `InkTree` returns to the same address.
| id : `String` | Used to check with the `SaveSystem` whether this choice has already been viewed.

### InkLineInfo
| Property | Description
| ---- | ---- 
| speaker : `String` | Name of speaker. Dialogue boxes use this to look up the `CharacterResource` using SaveSystem.get_character(...) in order to access that character's image.
| text : `String` | The text to be displayed.

<a id="adding-dialogue"></a>
## Adding Dialogue to Characters and Objects

We add dialogue to things in the game using a `TalkingObjectResource`. The `CharacterResource` class inherits from `TalkingObjectResource`. The `Interactable` class keeps a reference to a `TalkingObjectResource`, and the `NPC` class keeps a reference to a `CharacterResource`.

### TalkingObjectResource
Set these properties in the inspector. Be very careful about creating a `JSONArray`: you have to save both the new element inside the array AND the key-value pair in the Dictionary. Otherwise, you will be confused as to why the data keeps deleting itself. Sorry, Godot doesn't allow nested types naturally.

Make sure that the object you are adding dialogue to has the `Interactable` script attached, and drag and drop its associated `.tres` file into its `TalkingObjectResource` variable. `TalkingObjectResource`s and `CharacterResource`s should be located at `res://Singletons/SaveSystem/DefaultResources/`. It is important to keep them in this directory because SaveSystem copies these files

| Property | Description
| ---- | ---- 
| default_chats : `Dictionary[Globals.SCENES, JSON]` | A dictionary of default chats. You can set a default chat to play `Everywhere` or only in a specific room. If an object has a default chat for both `Everywhere` and the currently loaded room, the current room's default chat will take precedence.
| queue_chats : `Dictionary[Globals.SCENES, JSONArray]` | A dictionary of an array of one-off chats. Functions very similarly to above, except that it is a queue of chats that get deleted after being played. When interating with a talking object, it will check for queued chats first. If `queue_chats` is empty, the default chat will play instead (if there is one set.)

Use these commands to interact with a `TalkingObjectResource`.
| Command | Functionality
| ---- | ---- 
| TalkingObjectResource.start_chat() -> `void` | Plays the next dialogue available for this talking object (queue or default.)
| TalkingObjectResource.has_chats() -> `bool` | Returns `true` if there are any chats available for this character. This command is used to determine whether to show the character popup when the player gets close.

<a id="common-issues"></a>
## Common Issues

### 1. `"ERROR: no such item/task/character/etc..."`

This means we are missing a resource file for this item, or the name of the item is misspelled. Navigate to `res://Singletons/SaveSystem/DefaultResources/` and look for your item's `.tres` file, or create a new one. Make sure the name is spelled correctly, accounting for any spaces/capitalization/numbers. The `name` property is alllll the way at the bottom:

<img width="250" height="333" alt="image" src="https://github.com/user-attachments/assets/a7895996-df9b-4406-8ae0-f9cf307bd30f" />

### 2. I've set my `TalkingObjectResource` correctly but there is no dialogue even when the player is detected to be in range

There are two issues this usually stems from: first, a quirk of the SaveSystem. You are assigning the default `TalkingObjectResource`, but the one being used ingame is the one copied into or loaded from the save file. To get the active `TalkingObjectResource`, do something like this:

<img width="865" height="98" alt="image" src="https://github.com/user-attachments/assets/34d3d31b-6b7b-4880-aec1-55bd87dcda00" />
<img width="711" height="121" alt="image" src="https://github.com/user-attachments/assets/1a949e09-fbca-4f61-94b9-da53e83b7379" />


The second common mistake I've made is that I forget to change `DefaultResource.name` to something else once I duplicate it. Each name must be unique or you will accidentally get the wrong file for your character or object.

### 3. The player is not detected to be in range

Most likely an `InteractionDetector` problem. If there is no `InteractionDetector` already attached to the `Interactable`, it will create one automatically at runtime, which ~~often~~sometimes has the wrong bounds. Attach a new `InteractionDetector` to your node and edit the bounds of the `CollisionShape3D` to your liking.

<a id="ink-parser"></a>
# Ink Parser Overview

Hopefully you won't have to deal very often with bugs in the Ink parser. However, from time to time, things come up. The Ink JSON format has required me to do a lot of reverse-engineering to figure out what it's doing, so I'll put my main takeaways here, as well as a [link to the official (and annoyingly vague) docs](https://github.com/inkle/ink/blob/master/Documentation/ink_JSON_runtime_format.md).

<a id="ink-json-struct"></a>
## Ink JSON Structure

### Containers

Ink is "container"-based. "Containers" are arrays, and each line in the JSON file has an address consisting of its parent containers + its index inside its parent container. Containers can be named or unnamed, meaning they can be part of a dictionary or nested inside another container.

In this example, `root`, `root.0`, `root.0.2` and `root.0.2.b` are containers. However, the system omits `root`, and we are left with `0`, `0.2` and `0.2.b`.

<img width="509" height="528" alt="image" src="https://github.com/user-attachments/assets/884351ca-8606-4377-99b1-dcc677a16bda" />

### Text & Choices

Text for dialogue lines is prefixed with "^". Text for choices is inside "ev" "str" "/str" "/ev" tags, meaning it is in "string evaluation mode." More on evaluation mode later.

String (prefixed with speaker name):

<img width="496" height="29" alt="image" src="https://github.com/user-attachments/assets/797b4850-7829-4e1c-ab22-ba619791b8ae" />


Two choices. The content in the `"*"` is address the choice redirects to. The `flg` determines certain things about the choice, such as if it's conditional (1st bit is set), or only viewable once (5th bit is set).

<img width="238" height="413" alt="image" src="https://github.com/user-attachments/assets/e8911936-f33f-402a-a640-e7eddfc91f61" />

### Evaluation Mode and the Stack

Sometimes, choices or blocks of text are conditional. In that case, the JSON directs us to conduct some stack operations to determine if the content is visible. `InkParser` stores the stack commands in an Array and they are executed at runtime when the Ink singleton reads the `InkTree`.

This choice will only redirect to container `b` if `points >= 10`.

<img width="182" height="343" alt="image" src="https://github.com/user-attachments/assets/cbc8cf78-c4a4-41b7-b402-1736964a67d6" />
<img width="180" height="138" alt="image" src="https://github.com/user-attachments/assets/5b40e605-03df-4444-8589-e7fb7d743191" />

`VAR?` = push variable onto stack

`VAR=` = pop value off stack and store into variable

`^` (in addresses) = parent container

`c:` = means that the node is conditional and the value popped off the stack must equal what `c:` is assigned to for it to be displayed.

### Examples

Displays text "You're making progress." if `points` >= 5 && `points` < 10.

<img width="317" height="637" alt="image" src="https://github.com/user-attachments/assets/d06659e1-4b65-4618-9854-c87fc7cc997f" />

<a id="ink-parser-struct"></a>
## Ink Parser Data Structures

My old system read from the JSON at runtime without bothering to parse it into a new format. That lead to messy and unintelligible code. Now, my code parses JSON files into an `InkTree` containing `InkNode`s. At runtime, the Ink singleton parses JSON files, caches the last 4 used, and reads from them using `Ink.from_JSON`. Programmers access this indirectly using `DialogueSystem.begin_dialogue`. The following is an overview of the data structures found in an `InkTree`.

### InkAddress

Tracks the algorithm's location in the `InkTree`. Useful for starting dialogue from a certain place (such as when pausing/resuming text messaging), and for jumps/redirects.

| Property | Description
| ---- | ---- 
| tree : `InkTree` | The parent `InkTree`.
| container : `InkContainer` | The parent `InkContainer`.
| index : `int` | The index within the parent `InkContainer` the system is pointing at.

### InkNode

The basic component of an `InkTree`. Multiple classes inherit from `InkNode`, listed below.

| Property | Description
| ---- | ---- 
| parent_container : `InkContainer` | The parent `InkContainer`. If `null` that means its at the root of the JSON file.
| path : `String` | The path of the container (e.g. `0.2.b`)
| evaluation_stack_items : `Array` | An array of stack commands to be evaluated at runtime, which determine whether this `InkNode` is visible or applicable. Default is empty array.

| Command | Functionality
| ---- | ---- 
| InkNode.is_visible() -> `bool` | Conducts stack operations using `evaluation_stack_items` and returns a `bool` representing whether this InkNode is visible.

#### InkContainer

<img width="504" height="268" alt="image" src="https://github.com/user-attachments/assets/50bf8a5e-d74f-47e9-8b60-ef0640ab89da" />
<img width="265" height="140" alt="image" src="https://github.com/user-attachments/assets/3ad592d5-7795-4e40-9312-1fdcd5e24fa6" />
<img width="359" height="184" alt="image" src="https://github.com/user-attachments/assets/19d4eeb7-f0d7-4521-930a-f5824831c72f" />


| Property | Description
| ---- | ---- 
| name : `String` | The name of this container. Either a string (e.g. `b` or `basement_cult_convo1`) or a path (`0.2.6`)
| dialogue_lines : `Array[InkNode]` | **NAME IS MISLEADING!!** The dialogue lines, **nested `InkContainer`s, AND `InkRedirect`s** for this container.
| dialogue_choices : `Array[InkChoiceInfo]` | The choices that are displayed after the dialogue in this container is finished.
| redirects: `Dictionary[String, InkContainer]` | A dictionary of nested `InkContainer`s found at the very end of the current container, which are accessed by `InkRedirect`s.
| visits : `int` | Tracks the number of visits to this container.

#### InkChoiceInfo

<img width="209" height="210" alt="image" src="https://github.com/user-attachments/assets/c22a7f18-3233-4267-b674-0f11a4f4f65a" />

| Property | Description
| ---- | ---- 
| text : `String` | The text of the choice (what the dialogue box typically displays.)
| jump : `String` | The address in the `InkTree` this choice will jump to if selected using `DialogueSystem.make_choice(...)`. This is parsed into an `InkAddress` by the Ink Parser. **ONE EXCEPTION:** if `jump` is an empty string, `text` is actually meant to be the flavor text for the choice.
| once_only : `bool` | Whether this choice disappears after you've already chosen it and the `InkTree` returns to the same address.
| id : `String` | Used to check with the `SaveSystem` whether this choice has already been viewed.

#### InkLineInfo

<img width="498" height="112" alt="image" src="https://github.com/user-attachments/assets/b21dae0a-a58d-4bc9-8ccf-9a7eea5cfda2" />

| Property | Description
| ---- | ---- 
| speaker : `String` | Name of speaker. Dialogue boxes use this to look up the `CharacterResource` using SaveSystem.get_character(...) in order to access that character's image.
| text : `String` | The text to be displayed.

#### InkRedirect

<img width="303" height="74" alt="image" src="https://github.com/user-attachments/assets/0eef6713-8ff1-4094-a3e3-22370f797c0f" />
<img width="177" height="97" alt="image" src="https://github.com/user-attachments/assets/5c89da45-646b-44bb-9d9b-fc04230f45b2" />
<img width="357" height="76" alt="image" src="https://github.com/user-attachments/assets/be9cb87c-a29a-437c-bde1-f65f7e94367d" />

| Property | Description
| ---- | ---- 
| redirect : `String` | The path this redirect jumps to.

