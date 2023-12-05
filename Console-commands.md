**!!! With the commit I886d7b3f07565b17306d3c17375e197e6eab25f5 on 2023-12-05, all console commands are removed for rework !!!**

Console- and Script execution uses degreens, the commands convert them to radians.

The argument spatial means a string.
1. When it is "player", it uses the player added via AddPlayer, if any.
1. When it is "this", use the caller spatial.
1. When it is "root", use the root node.
1. Else look for a child with this name of the caller spatial (if being a node).
1. Else look for a child with this name of the root node.
1. Else throw Exception.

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

## AddModel file x y z sX sY sZ rX rY rZ

Adds a model from a definition file (usual from directory Models/) and transforms it.

file The file path (string)

x X-Translate (float)

y X-Translate (float)

z X-Translate (float)

sX Scale X (float)

sY Scale X (float)

sZ Scale X (float)

rX Rotate angle along X axis (float)

rY Rotate angle along Y axis (float)

rZ Rotate angle along Z axis (float)

Done: After the model was added (enquered).

## AddCharacter file x y z sX sY sZ rX rY rZ

Adds a character from a definition file (usual from directory Character/) and transforms it. A Character is the connection
between Model, Physic, Controls and something.

file The file path (string)

x X-Translate (float)

y X-Translate (float)

z X-Translate (float)

sX Scale X (float)

sY Scale X (float)

sZ Scale X (float)

rX Rotate angle along X axis (float)

rY Rotate angle along Y axis (float)

rZ Rotate angle along Z axis (float)

Done: After the character was added (enquered).

## AddPlayer file x y z sX sY sZ rX rY rZ

Adds a player from a definition file (usual from directory Character/), transforms it and do some extra jobs like setting
up a camera. A Player object has special requirements to the Character definition. A second call reverse the first add first.

file The file path (string)

x X-Translate (float)

y X-Translate (float)

z X-Translate (float)

sX Scale X (float)

sY Scale X (float)

sZ Scale X (float)

rX Rotate angle along X axis (float)

rY Rotate angle along Y axis (float)

rZ Rotate angle along Z axis (float)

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

Set the local translation of this spatial (and world translation of possible RigidBodyControl or CharacterControl on the spatial referred with the "spatial" argument (e. G. no childs, if spatial is a node)).

spatial see above (string)

x X-Part of location (float)

y Y-Part of location (float)

z Z-Part of location (float)

Done: Immediately

## SetSpatialRotation spatial x y z

Set the local rotation of this spatial (and world rotation of possible RigidBodyControl or CharacterControl on the spatial referred with the "spatial" argument (e. G. no childs, if spatial is a node)).

spatial see above (string)

x X-Angle of the rotation (float)

y Y-Angle of the rotation (float)

z Z-Angle of the rotation (float)

Done: Immediately

## SetCull spatial cull

spatial see above (string)

cull Either "always", "dynamic", "inherit" or "never" (string)

Done: Immediately

## Unload

Remove the caller spatial from world. (Unstable!)

## TurnTo spatial b

Turns the caller sparial in the direction of the argument (TODO)

spatial see above (string)

b If true, don't change the Y direction (boolean)

Done: Immediate

## MoveTo spatial speed b

Move the caller sparial one step toward the argument spatial. (TODO)

spatial see above (string)

speed Step len multiplier

b If true, don't move in Y direction (boolean)

Done: Immediate

## MoveTo spatial speed b

Move the caller sparial one step toward the argument spatial. (TODO)

spatial see above (string)

speed Step len multiplier

b If true, don't move in Y direction (boolean)

## UnloadScene

Removes all from root node, then set the player cull always and reattach him (if one, UNSTABLE).

Done: Immediately

## SetSpatialAnim spatial anim looped

Set the Animation for this spatial.

spatial see above (string)

anim Name of the animation (string)

looped If the animation should get looped (boolean)

Done: If looped true immediately, else after the animation is done.

## MoveLinearTo spatial speed x y z

Start moving the spatial in one line to the coordinates

spatial see above (string)

speed Speed multiplicator (float)

x X-Part of location (float)

y Y-Part of location (float)

z Z-Part of location (float)

Done: When the movement was done.

## RotateLinearBy spatial speed x y z

Start Rotate the spatial.

spatial see above (string)

speed Speed multiplicator (float)

x Angle along X-Axis (float)

y Angle along Y-Axis (float)

z Angle along Z-Axis (float)

Done: When the rotating was done.

## PrintSpatialTransform spatial

Print local translation, -scale and -rotation to stderr.

spatial see above (string)

## PrintScenegraphJson spatial

Prints brief (name, class, childs if node) information recursively about all Spatials starting with "spatial" as JSON to stderr.

spatial see above (string)

Done: Immediate

## DetachSpatial spatial

Detach the found spatial from SceneGraph but don't touch physic or other.

spatial see above (string)

Done: Immediate

## CreateSky s type

Creates and attach a Sky. It is only possible to have one sky.

s The texture to create the Sky from (string)
type The type of the Sky (cube, sphere or equirect) (string)

Done: Immediately

## RemoveSky

Removes the acutal sky (if any).

Done: Immediately

# Character

## AddCharacterControlCommand spatial r h stepHeight

(Experimental) Adds a CharacterControl using a CapsuleCollisionShape together with an adapter class to the spatial. A spatial can only have one CharacterControl

spatial see above (string)

r Radius of the Capsule (float)

h Height of the Capsule (float)

stepHeight Step height of the CharacterControl (float)

Done: Immediate

## RemoveCharacterControlCommand spatial

Removes the CharacterControl and the adapter class from spatial, if any.

spatial see above (string)

Done: Immediate

# Audio

## CreateAudioNode spatial name f buffer|stream

Create an audio node and add them to scene graph.

spatial see above (string)

name Name of the new Node. (string)

f Path of the audio file to load. (string)

buffer|stream If the Audio file should get buffered or streamed. (string)

Done: Immediate

## PlayAudio spatial

Gets the AudioNode from scene graph and start or resume playing.

spatial see above (string)

Done: Immediate

## PauseAudio spatial

Gets the AudioNode from scene graph and pause playing.

spatial see above (string)

Done: Immediate

## StopAudio spatial

Gets the AudioNode from scene graph and stop playing.

spatial see above (string)

Done: Immediate

## SetAudioDirectional spatial b

Set the AudioNode directional.

spatial see above (string)

b true or false (boolean)

Done: Immediate

## SetAudioPositional spatial b

Set the AudioNode positional.

spatial see above (string)

b true or false (boolean)

Done: Immediate

## SetAudioLooping spatial b

Set the AudioNode looping.

spatial see above (string)

b true or false (boolean)

Done: Immediate

## SetAudioTimeOffset spatial f

Set the AudioNode time offset.

spatial see above (string)

f the offset (float)

Done: Immediate

## SetAudioPitchOffset spatial f

Set the AudioNode pitch offset.

spatial see above (string)

f the pitch offset (float)

Done: Immediate

## SetAudioVolume spatial f

Set the AudioNode volume.

spatial see above (string)

f the volume (float)

Done: Immediate

## SetRefDistance spatial f

Set the AudioNode ref distance.

spatial see above (string)

f the ref distance (float)

Done: Immediate

## SetMaxDistance spatial f

Set the AudioNode max distance.

spatial see above (string)

f the max distance (float)

Done: Immediate

# Light

## AddAmbientLight spatial r g b a

Attach an ambient light to this spatial

spatial see above (string)

r Red-value (float, 0.0 - 1.0)

g Green-value (float, 0.0 - 1.0)

b Blue-value (float, 0.0 - 1.0)

a Alpha-value (float, 0.0 - 1.0)

Done: Immediately

## AddDirectionalLight spatial r g b a x y z

Attach a directional light to this spatial

spatial see above (string)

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

spatial see above (string)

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

spatial see above (string)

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

Done: Immediately

## SetLanguageKey s

Sets the language key.

s The new language key. (string)

Done: Immediately

## ShowControlledTextFromFile f

Show a text box containing the content of a file and add key listeners to submit. The file url is generated as "<f>_<languageKey>.txt".

f The first part of the text file. (string)

Done: After the last letter is added to the box and the player "submitted".

# Camera:

## SetCameraFrustumFar f

Set the frustum far (e. G. the view distance) of the Camera.

f The new frustum far (float)

Done: Immediately

## SetCameraFrustumNear f

Set the frustum near of the Camera.

f The new frustum near (float)

Done: Immediately

## SetCameraFrustumLeft f

Set the frustum left of the Camera.

f The new frustum left (float)

Done: Immediately

## SetCameraFrustumRight f

Set the frustum right of the Camera.

f The new frustum right (float)

Done: Immediately

## SetCameraFrustumBottom f

Set the frustum bottom of the Camera.

f The new frustum bottom (float)

Done: Immediately

## SetCameraFrustumTop f

Set the frustum top of the Camera.

f The new frustum top (float)

Done: Immediately

## FlycamMoveSpeed s

Set the movement speed of the FlyCam.

s speed (float)

Done: Immediately

## SetFlycamEnabled b

Enable or disable the FlyByCamera.

b if the FlyByCamera should be enabled (boolean)

Done: Immediately

## DebugChaseCamera

Prints the ChaseCam location values to screen.

Done: Immediately

## PrintChaseCamera

Writes the ChaseCam location to stderr.

Done: Immediately

## SetCameraTransform h v z

Sets the location of the actual ChaseCam.

h Horizontal (float)

v Vertical (float)

z Zoom (float)

Done: Immediately

## AddChaseCamera spatial

Adds an (initial disabled) ChaseCamera to the spatial. It's only allowed to add one ChaseCamera per spatial.

spatial see above (string)

Done: Immediately

## RemoveChaseCamera spatial

Removes the ChaseCamera from the spatial.

spatial see above (string)

Done: Immediately

## SetChaseCameraTransform spatial h v z

Sets the location of ChaseCamera of the spatial.

spatial see above (string)

h Horizontal (float)

v Vertical (float)

z Zoom (float)

Done: Immediately

## SetChaseCameraEnabled spatial s

Enable or disable the ChaseCamera of the spatial.

spatial see above (string)

s Either "on" or "off" (string)

Done: Immediately

# Filters

## FadeIn

Fade the screen in.

Done: When the screen was faded in or FadeIn or FadeOut was called again, whatever occurs first.

## FadeOut

Fade the screen out.

Done: When the screen was faded out or FadeIn or FadeOut was called again, whatever occurs first.

## SetFadeDuration f

Set the duration of fade in seconds.

f the new fade duration in seconds (float)

Done: Immediately

# Variables

## SetVariable type name value

Sets a Variable.

type Type of the variable (string)

name Name of the variable (string)

value Value of the variable (boolean or integer)

Done: Immediately

## IncVariable type name

Increment a variable by 1. Must be from type integer.

type Type of the variable (string)

name Name of the variable (string)

Done: Immediately

## ClearVariablenType type

Remove all variables of this type.

type Type of the variable (string)

Done: Immediately

## ClearVariables

Remove any variable

Done: Immediately

# Debug

## DebugBullet s

Activate or Deactivate the debug values of the physic engine.

s Either "on" or "off" (string)

Done: Immediately

## Profiler s

Activate one of the profilers.

s Either "basic", "detail" or "off" (string)

Done: Immediately

## SetStats s

Activate or deactivate showing of actual FPS and other stuff.

s Either "on" or "off" (string)

Done: Immediately

# Misc:

## Exec f

Execute a script file ("parallely")

f The path to the script file. (string)

Done: After the script executes complete and all started commands are done.

## SetScreenshotDirectory f

Set the direction to store screenshots.

f The new directory for screenshots. (string)

Done: Immediately

## TakeScreenshot

Schedule to create a Screenshot next frame.

Done: Immediately