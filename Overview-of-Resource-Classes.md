# Intro

We use resources to store information for almost everything. Below are outlines for the types of resource classes we have implemented.

1. [CharacterResource](#character-resource)
2. [TaskResource](#task-resource)
3. [InventoryItemResource](#inventory-item-resource)
4. [DialogueBoxResource](#dialogue-box-resource)
5. [ChatResource](#chat-resource)
6. [Ink Data Structures](#ink-classes)

<a id="character-resource"></a>
# CharacterResource

Script: `character_properties_script.gd`

Stores character info.

## Properties

| Property | Type | Description
| --- | --- | ---
| name | `String` | Character's name
| image_full | `CompressedTexture2D` | Full character image
| image_torso | `CompressedTexture2D` | Character image from the waist up (used in dialogue box)
| name_color | `String` | BBCode for the character's custom name color in dialogue (if none it will be assigned the dialogue box's default color)
| text_color | `String` | BBCode for the character's custom text color in dialogue
| default_chat | `JSON` | The default dialogue that plays on interacting, if no other dialogues are loaded
| upcoming_chats | `Array[JSON]` | A queue of dialogue files that will play from oldest to newest when the player interacts with the character

**Social media-related:**

| Property | Type | Description
| --- | --- | ---
| profile_image | `CompressedTexture2D` | Profile image that appears in text messages and the social media app
| profile_tag | `String` | The character's tag on social media
| profile_quote | `String` | Quote that appears on the character's profile when viewed in the social media app
| profile_join_date | `String` | The date, Month X, 20XX, on which the character joined the social media app
| profile_friends | `int` | The number of friends the character has on the social media app

## Functions

| Function | Parameters | Description
| --- | --- | ---
| load_chat | json : `JSON` | Load `JSON` file into `upcoming_chats`. Emits signal `unread`, meaning there are unseen dialogues for this character
| start_chat | none | Start dialogue with the first chat in `upcoming_chats`
| end_chat | none | Remove the first dialogue from the queue, making room for the next dialogue

<a id="task-resource"></a>
# TaskResource

Script: `task_properties_script.gd`

Stores task info, which appears in the Journal when that task is assigned. Tasks are currently assigned and marked complete through the [DialogueSystem Ink commands /give_task and /complete_task](https://github.com/Sunday-Studio-Team/DeathParty-Public-Wiki/wiki/DialogueSystem-for-Writers#custom-commands).

## Properties

| Property | Type | Description
| --- | --- | ---
| name | `String` | Task name
| description | `String` | Task description (appears when task is clicked in journal)
| assigned | `bool` | Whether this task is assigned to the player
| finished | `bool` | Whether this task has been completed by the player
| time_updated | `float` | The last time this task was updated (no command to "update" task yet)

`TaskResources` don't only hold information. They also instantiate and control the nodes that appear in the Journal.

## Functions

| Function | Parameters | Description
| --- | --- | ---
| instantiate | none | Create a task node for this task in the Journal task list
| update | none | Updates `time_updated` to be the current time
| complete | none | Sets `finished` to true

<a id="inventory-item-resource"></a>
# InventoryItemResource

Script: `inventory_properties_script.gd`

Stores inventory item info, which appears in the item viewer. Inventory items are currently given and removed through the [DialogueSystem Ink commands /give_item and /remove_item](https://github.com/Sunday-Studio-Team/DeathParty-Public-Wiki/wiki/DialogueSystem-for-Writers#custom-commands).

## Properties

| Property | Type | Description
| --- | --- | ---
| name | `String` | Item name
| description | `String` | Item description
| model | `PackedScene` | 3D model of item (appears in inventory)
| inventory_scale | `float` | What scale this item appears at in the inventory (can differ based on model sizes)
| inventory_position | `Vector2` | The X and Y positions this item appears at in the inventory (because the items don't appear in a uniform grid.) This is offset from the position of `InventoryItemsContainer` in `bookflip_collisionbody.tscn`

## Functions

No functions.

<a id="dialogue-box-resource"></a>
# DialogueBoxResource

This resource stores a huge amount of styles data for a custom DialogueBox, which is applied through DialogueSystem.

## Properties

**Prefabs:**

| Property | Type | Description
| --- | --- | ---
| dialogue_box | `PackedScene` | **Only if the dialogue box is spawned rather than pre-existing.** The `Control`-based scene that will be spawned when in dialogue
| dialogue_line | `PackedScene` | `Control`-based scene that will contain the dialogue line (e.g. an individual text gray message)
| choice_button | `PackedScene` | `Control`-based scene that will contain a choice
| protagonist_dialogue_line | `PackedScene` | `Control`-based scene containing dialogue lines spoken by the player (e.g. blue text message when player send message, instead of gray)

**Style:**

| Property | Type | Description
| --- | --- | ---
| text_font | `FontFile` | Default font for dialogue and choice text
| name_font | `FontFile` | Default font for names (if you have an individual text box for the speakers' names)
| text_size | `int` | Default text font size
| name_size | `int` | Default name font size
| choice_size | `int` | Default choice font size
| default_text_color | `String` | Default BBCode for text font color
| default_name_color | `String` | Default BBCode for name font color
| default_choice_color | `String` | Default BBCode for choice font color
| line_separation | `int` | Separation between lines of wrapped text

**Functionality:**

| Property | Type | Description
| --- | --- | ---
| include_speaker_in_text | `bool` | If true, will insert "Character Name:" in front of any text, inside the same label (rather than having an individual label for character names)
| prefix_choices_with_player_name | `bool` | Same as above, but for inserting "YOU:" in front of text spoken by the player
| clear_box_after_each_dialogue | `bool` | Clear box after each line spoken, or show chat history
| text_animation | `String` | Currently only `typewriter` and `none` are supported
| image_key | `String` | Which character image to use (e.g. "full" to use `image_full`, or "torso" for `image_torso`)

## Functions

No functions.

<a id="chat-resource"></a>
# ChatResource

This resource stores information about a phone chat that appears in the messages app. Functions a lot like a [CharacterResource](#character-resource).

Script: `Chat.gd`

## Properties

| Property | Type | Description
| --- | --- | ---
| name | `String` | Chat name (can be an individual person OR a group chat)
| image | `CompressedTexture2D` | Image that appears in contacts section (can be profile picture or group chat image)
| upcoming_chats | `Array[JSON]` | Queue of dialogues (first one gets played first, new ones get added to the end)
| past_chats | `Array[InkLineInfo]` | A history of past dialogues that gets loaded when entering the chat
| display_message | `String` | The first line in a pending dialogue, which gets displayed in the contact list
| chat_in_progress | `bool` | Whether the chat is currently in progress (because chats can be paused and returned to)
| saved_ink_state | `InkResource` | The Ink hierarchy the chat is currently paused at (so it can be reloaded)

## Functions

| Function | Parameters | Description
| --- | --- | ---
| load_chat | json : `JSON` | Load `JSON` file into `upcoming_chats`. Emits signal `unread`, meaning there are unseen dialogues for this character
| start_chat | none | Start dialogue with the first chat in `upcoming_chats`
| end_chat | none | Remove the first dialogue from the queue, making room for the next dialogue
| pause_chat | current_conversation : `Array[InkLineInfo]` | Pause chat (saves current Ink hierarchy and messages)
| update_chat_info | none | Sets the display chat to the first line of the first dialogue in the queue

<a id="ink-classes"></a>
# Ink Data Structures

We use two classes as data structures for Ink. `InkLineInfo` contains information about text lines, and `InkChoiceInfo` contains information about dialogue choices.

## InkLineInfo

Script: `ink_dialogue_line_info.gd`

### Properties

| Property | Type | Description
| --- | --- | ---
| speaker | `String` | Name of character saying the line
| text | `String` | The line being said

## InkChoiceInfo

Script: `ink_dialogue_choice_info.gd`

### Properties

| Property | Type | Description
| --- | --- | ---
| text | `String` | The choice's text
| jump | `String` | The Ink hierarchy redirect for that choice
