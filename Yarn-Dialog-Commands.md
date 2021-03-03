Dialog commands always start with the command name, then the target actor name (if targeting an actor), then additional parameters.  
If you want the command to run while the dialog is happening, make sure you put the command before the new line of dialog.  
```
<<face Player 1 0>>
Player:: What's over there!?
```   
will have the player face 1,0 while the dialog pops up, while   
```
Player:: What's over there!?
<<face Player 1 0>>
```  
will have the player say the line, and not turn until continue is pressed and the next line of dialog appears.

---

# Dialog Commands

## Wait
**wait** string **time**  
Pauses the dialogue for a specified number of seconds, and then resumes. You can use integers (whole numbers), or decimals.  
`<<wait 2>>`  

## Stop
**stop**  
Immediately ends the dialogue, as though the game had reached the end of a node. Use this if you need to leave a conversation in the middle of an if statement, or a shortcut option.  
`<<stop>>`

## Hide Dialog Box

**hideBox**  
Calls onHideBox UnityEvent. Used to hide the dialogue box while a dialogue is still running  
`<<hideBox>>`

## Auto Continue Dialog

**autoContinue** float **time** = 0  
Does not show the continue button, instead auto continues to the next line of dialogue.  
time is how long in seconds to wait after the dialogue is completed to continue. Defaults to 0 seconds  
Goes before the line that will autoContinue  
```
<<autoContinue .5>>
Player:: This text will advance automatically after .5 seconds
```

## Set Text Speed

**textSeed** float **speed**  
Set text to display new character every speed seconds. if speed is < 0, reset to default text speed  
`<<textSpeed .2>>`  
`<<textSpeed -1>>`

---

# Actor Commands

## Move Actor

**move** string **actorName**, string **locationName**  
Moves and actor with actorName to a location with locationName.  
`<<move actor1 location 1>>`  
**moveInstant** string **actorName**, string **locationName**  
Sets the position of an actor with actorName to a location with locationName.  
`<<moveInstant actor1 location1>>`  
**moveWait** string **actorName**, string **locationName**  
Moves and actor with actorName to a location with locationName, but waits until the actor as reached location to continue dialogue.  
`<<moveWait actor1 location1>>`

## Set Actor Facing Direction

**face** string **actorName**, string **xDirection**, string **zDirection**  
`<<face Player 0 1>>`  
set facing direction for actor  
if blank or 0 0, will follow actors move direction  

`<<face Player>>`

---

# Camera Commands

## Set Camera

**cam** string **cameraName**  
`<<cam testCam>>`  
transitions to cinemachine virtual camera with name cameraName

## Tracking Camera

**cam** **track**  
`<<cam track>>`  
Activates the tracking cam. This will enable a Cinemachine camera, which can be set in CameraCommand component, and set that camera's Follow and Look At targets to the transform of the current Actor. The current Actor is determined when the name is split in the DialogSplitter component.  
This is useful for focusing on multiple characters in a dialog without having to setup/switch a lot of cameras.

## Reset Camera

**cam**  
`<<cam>>`  
disables camera activated from this command, usually used to return to the player cam during/after dialog

---

# Misc Commands

## Unity Event

**unityEvent** int **eventIndex**
Invokes a UnityEvent from UnityEventCommand's array of UnityEvents. eventIndex determines which index in the array to invoke.  
Setup the events from the UnityEventCommand component on the Dialog Stuff/Dialogue Commands game object.  
`<<unityEvent 1>>`

## Fade In/Out

**fadeIn** string **colorName**, float **time**  
Fade's a fullscreen panel from full colorName to transparent over time seconds  
`<<fadeIn black 1>>`  
**fadeOut** string **colorName**, float **time**  
Fade's a panel from full transparent to colorName over time seconds  
`<<fadeOut black 1>>`