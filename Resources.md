# Intro

We use resources to store information for almost everything. Below are outlines for the types of resource classes we have implemented.

1. [CharacterResource](#character-resource)
2. [TaskResource](#task-resource)

<a id="character-resource"></a>
## CharacterResource

Stores character info. Contains the following properties:

| Property | Type | Description
| --- | --- | ---
| name | `String` | Character's name
| image_full | `CompressedTexture2D` | Full character image
| image_torso | `CompressedTexture2D` | Character image from the waist up (used in dialogue box)
| name_color | `String` | BBCode for the character's custom name color in dialogue (if none it will be assigned the dialogue box's default color)
| text_color | `String` | BBCode for the character's custom text color in dialogue

**Social media-related:**

| Property | Type | Description
| --- | --- | ---
| profile_image | `CompressedTexture2D` | Profile image that appears in text messages and the social media app
| profile_tag | `String` | The character's tag on social media
| profile_quote | `String` | Quote that appears on the character's profile when viewed in the social media app
| profile_join_date | `String` | The date, Month X, 20XX, on which the character joined the social media app
| profile_friends | `int` | The number of friends the character has on the social media app

<a id="task-resource"></a>
## TaskResource

Stores task info, which appears in the Journal when that task is assigned. Tasks are currently assigned and marked complete through the [DialogueSystem Ink commands /give_task and /complete_task](https://github.com/Sunday-Studio-Team/DeathParty-Public-Wiki/wiki/DialogueSystem-for-Writers#custom-commands).

| Property | Type | Description
| --- | --- | ---
| name | `String` | Task name
| description | `String` | Task description (appears when task is clicked in journal)
| assigned | `bool` | Whether this task is assigned to the player
| finished | `bool` | Whether this task has been completed by the player
| time_updated | `float` | The last time this task was updated (no command to "update" task yet)

`TaskResources` don't only hold information. They also instantiate and control the nodes that appear in the Journal