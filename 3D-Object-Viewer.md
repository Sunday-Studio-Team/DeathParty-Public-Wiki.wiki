## Intro

The 3D Object Viewer is a UI Node that displays a 3D object that the player can interact with.

## **In order for your object to be interactable, it must be of/inherit from one of the following classes:**

### ObjectViewerInteractable

Comes with the following overridable methods, which are automatically called by `interact.gd`:

``on_mouse_down()`` - Called when user clicks on object

``on_mouse_up()`` - Called when user releases click on object

``enter_hover()`` - Called when user hovers over object

``exit_hover()`` - Called when user exits hover on object

### ObjectViewerDraggable extends ObjectViewerInteractable

An object with this class can be dragged along a plane parallel to its X and Z axes. Can be constrained to either axis.

### ObjectViewerRotatable extends ObjectViewerInteractable

An object with this class will be rotated in the mouse when the user clicks and drags on it.

**NOTE: You can make a scene that includes several different `ObjectViewerInteractable`s (for example: a rotatable box with a sliding component)