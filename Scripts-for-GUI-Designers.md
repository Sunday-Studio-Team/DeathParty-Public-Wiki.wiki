# Table of Contents
1. [Handy Scripts](#handy-scripts)
2. [Help! My GUIs aren't behaving properly!](#help-me)

<a id="handy-scripts"></a>
## Handy Scripts
`default_gui_button.gd`: attach this to a `Button`. Assign the element you want to toggle the visibility of.

`scroll_container.gd`: attach this to a `ScrollContainer`. This causes it to automatically scroll down when a new element is added or content overflows.

`resize_to_text.gd`: attach this to a `Control`. It will automatically resize depending on the size of the `RichTextLabel` you designate.

<a id="help-me"></a>
## Help! My GUIs aren't behaving properly!
Did you...

...expand your containers?

![image](https://github.com/user-attachments/assets/b8445a3c-acec-4af2-820c-14e4940643f4)

...enable Fit Content for `RichTextLabels`? (Important for custom dialogue lines: it expands the parent container if the text overflows. Make sure its Layout Mode is "Anchors"!)

![image](https://github.com/user-attachments/assets/e901c413-1246-47aa-ae3a-8055f3b9952a)


...set the correct text color? (White on white is invisible!)

![image](https://github.com/user-attachments/assets/0eb1e8e0-e17d-46ae-b4ac-fb46561e1fa5)

...make sure your positioning is anchor-based (i.e. positioned relative to its parent)?

![image](https://github.com/user-attachments/assets/4eae0d67-dad0-4ce6-ba75-145477a6f839)

