# Door Classes

**DoorSwing**

Simply door that can be opened by player's action key. Open and close both ways.

- custom door asset missing


***


**DoorKeySwing**

A door that is opened by a key. To trigger an event player needs to be inside a trigger box and must hold a key. A key is released when an event is triggered and it will not be able to pick it up again (it will stay in keyhole).

_Trigger box_   -> resizable but it influences its child components (door asset).

_keyStartPoint_ -> scene component where key one triggered moves to before going into the hole. Should be somewhere in front of the keyhole.

_keyEndPoint_   -> scene component where key ends its movement. Should be inside the keyhole.

- missing custom door asset.
- the key move to the hole can be improved. Actor forward vector is instantly set to the hole direction so it doesn't look so nice.


***

**DoubleTriggerBoxDoor**

It has 2 trigger boxes. Each of them needs to contain one key in order to make the door open.

- missing custom door asset
- it is modified, old DoorKeySwing class that doesn't include key animation. Needs improvements if we are going to use it.


***


# Player control classes

**DoorLogic**

Connects DoorSwing and FirstPersonCharacter blueprint so the player can use doors.


***

**KeyControl**

Connects DoorKeySwing and FirstPersonCharacter blueprint so the player can use key.

***

# Other

**DoorKey**

Key container

- No key asset