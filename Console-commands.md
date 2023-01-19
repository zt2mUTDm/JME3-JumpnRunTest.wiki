Console- and Script execution uses degreens, the commands convert them to radians.

The argument spatial means a string.
1. 1) When it is "player", it uses the player added via AddPlayer, if any.
1. 2) When it is "this", use the caller spatial.
1. 3) When it is "root", use the root node.
1. 4) Else look for a child with this name of the caller spatial (when being node).
1. 5) Else look for a child with this name of the root node.
1. 6) Else throw Exception.

# Only available in scripts:

## waitfor i

Pause the executing, until the command signales it is done.

i 0 is the previouse command, 1 the second-previous and so on (integer)

## atomar
...
## endatom

Execute the whole atomar block in one step.


## sleep f

Pause the execution around f seconds

f seconds to wait (float)

# Game Elements:

## AddModel file x y z sX sY sZ

Adds a model from a definition file (usual from directory Models/) and transforms it.

file The file path (string)
x X-Translate (float)
y X-Translate (float)
z X-Translate (float)
sX Scale X (float)
sY Scale X (float)
sZ Scale X (float)

Done: After the model was added (enquered).

## AddCharacter file x y z sX sY sZ

Adds a character from a definition file (usual from directory Character/) and transforms it. A Character is the connection
between Model, Physic, Controls and something.

file The file path (string)
x X-Translate (float)
y X-Translate (float)
z X-Translate (float)
sX Scale X (float)
sY Scale X (float)
sZ Scale X (float)

Done: After the character was added (enquered).


## AddPlayer file x y z sX sY sZ

Adds a player from a definition file (usual from directory Character/), transforms it and do some extra jobs like setting
up a camera. A Player object has special requirements to the Character definition. A second call reverse the first add first.

file The file path (string)
x X-Translate (float)
y X-Translate (float)
z X-Translate (float)
sX Scale X (float)
sY Scale X (float)
sZ Scale X (float)

Done: After the player was added (enquered).


## SetPlayerEnabled s

Disable or enable the player. This is not only for the control but also some collision detections.

s "on" or "off" (string)

Done: Immediately

## SetPlayerControlEnabled s

Disable or enable the player control.

s "on" or "off" (string)

Done: Immediately


# Spatial:

## SetSpatialTranslation spatial x y z

Set the translation of this spatial.

spatial see above
x X-Part of location (float)
y Y-Part of location (float)
z Z-Part of location (float)

Done: Immediately

## SetCull spatial cull

spatial see above
cull Either "always", "dynamic", "inherit" or "never" (string)

Done: Immediately

## Unload

Remove the caller spatial from world. (Unstable!)

## TurnTo spatial b

Turns the caller sparial in the direction of the argument (TODO)

spatial see above
b If true, don't change the Y direction (boolean)

Done: Immediate

## MoveTo spatial speed b

Move the caller sparial one step toward the argument spatial. (TODO)

spatial see above
speed Step len multiplier
b If true, don't move in Y direction (boolean)

Done: Immediate

## MoveTo spatial speed b

Move the caller sparial one step toward the argument spatial. (TODO)

spatial see above
speed Step len multiplier
b If true, don't move in Y direction (boolean)

## UnloadScene

Removes all from root node, then set the player cull always and reattach him (if one, UNSTABLE).

Done: Immediately

## SetSpatialAnim spatial anim looped

Set the Animation for this spatial.

spatial see above
anim Name of the animation (string)
looped If the animation should get looped (boolean)

Done: If looped true immediately, else after the animation is done.

## MoveLinearTo spatial speed x y z

Start moving the spatial in one line to the coordinates

spatial see above
speed Speed multiplicator (float)
x X-Part of location (float)
y Y-Part of location (float)
z Z-Part of location (float)

Done: When the movement was done.

## RotateLinearBy spatial speed x y z

Start Rotate the spatial.

spatial see above
speed Speed multiplicator (float)
x Angle along X-Axis (float)
y Angle along Y-Axis (float)
z Angle along Z-Axis (float)

Done: When the rotating was done.

# Light

## AddAmbientLight spatial r g b a

Attach an ambient light to this spatial

spatial see above
r Red-value (float, 0.0 - 1.0)
g Green-value (float, 0.0 - 1.0)
b Blue-value (float, 0.0 - 1.0)
a Alpha-value (float, 0.0 - 1.0)

Done: Immediately

## AddDirectionalLight spatial r g b a x y z

Attach a directional light to this spatial

spatial see above
r Red-value (float, 0.0 - 1.0)
g Green-value (float, 0.0 - 1.0)
b Blue-value (float, 0.0 - 1.0)
a Alpha-value (float, 0.0 - 1.0)
x X-Part of direction vector (float)
y Y-Part of direction vector (float)
z Z-Part of direction vector (float)

Done: Immediately

## AddSpotLight spatial r g b a lx ly lz dx dy dz r ia oa

Attach a spot light to this spatial

spatial see above
r Red-value (float, 0.0 - 1.0)
g Green-value (float, 0.0 - 1.0)
b Blue-value (float, 0.0 - 1.0)
a Alpha-value (float, 0.0 - 1.0)
lx X-Part of location (float)
ly Y-Part of location (float)
lz Z-Part of location (float)
dx X-Part of direction vector (float)
dy Y-Part of direction vector (float)
dz Z-Part of direction vector (float)
r Range (float)
ia Inner Angle (float)
oa Outer Angle (float)

Done: Immediately

## AddPointLight spatial r g b a x y z r

Attach a point light to this spatial

spatial see above
r Red-value (float, 0.0 - 1.0)
g Green-value (float, 0.0 - 1.0)
b Blue-value (float, 0.0 - 1.0)
a Alpha-value (float, 0.0 - 1.0)
x X-Part of location (float)
y Y-Part of location (float)
z Z-Part of location (float)
r Light radius (float)

Done: Immediately

# Text

## SetTextCull cull

Sets the CullHint of the text box node 

cull Either "always", "dynamic", "inherit" or "never" (string)

Done: Immediate

## ShowText text...

Show a text box containing the arguments. All arguments are separated by spaces.

text... One or more arguments (string)

Done: After the last letter is added to the box.

## ShowControlledText text...

Show a text box containing the arguments and add key listeners to submit. All arguments are separated by spaces.

text... One or more arguments (string)

Done: After the last letter is added to the box and the player "submitted".

## ClearText

Clear the text box texts.

Done: Imediately