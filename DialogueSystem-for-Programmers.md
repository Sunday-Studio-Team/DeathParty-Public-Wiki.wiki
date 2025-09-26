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
| DialogueSystem.begin_dialogue(`file : JSON`, `in_phone : bool = false`) | Starts a dialogue from a JSON file, either in the phone or in the main dialogue box.
| DialogueSystem.make_choice(`choice : InkChoiceInfo`) | Sets the new InkAddress (spot in the `InkTree`) and continues the dialogue sequence.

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
