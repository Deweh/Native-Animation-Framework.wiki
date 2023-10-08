## Terminology

* **Defaultable:** Attributes that are defaultable can be defined in the `defaults` node at the root of an XML file. If a node in the XML file is missing the corresponding attribute, NAF will instead use the value on the `defaults` node.

* **Required:** Nodes/attributes that are required must be present in the XML file in the correct structure (or present on the `defaults` node if the attribute is defaultable), or else NAF will output an error to the log and ignore the node.

## How NAF Maps XMLs

Before mapping an XML file, NAF checks if the first node in the file is named one of the following: "animationData", "raceData", "positionData", "morphSetData", "equipmentSetData", "actionData", "animationGroupData", "furnitureData", "positionTreeData", "tagData". If so, it treats that node as the root of the XML file. Otherwise, the file itself is treated as the root.

Once the root is determined, NAF checks all the immediate children of the root to see if they are named any of the following: "race", "animation", "faceAnim", "position", "morphSet", "equipmentSet", "action", "animationGroup", "group", "tree", "tag". For each match, it parses that node as the corresponding type, as noted below. Nodes that don't match are ignored.

## XML Types

* [race](#race)
* [animation](#animation)
* [faceAnim](#faceAnim)
* [position](#position)
* [morphSet](#morphSet)
* [equipmentSet](#equipmentSet)
* [action](#action)
* [animationGroup](#animationGroup)
* [group](#group)
* [tree](#tree)
* [tag](#tag)

## race

It's important to note that internally, NAF does not filter for specific races. It filters for behavior graphs.
This means if race A and race B both use the same behavior graph, you only need to make a race node for race A,
and NAF will automatically treat race B as race A.
Race nodes have no child nodes, and have the following possible attributes:

### skeleton
The skeleton identifier that this race will be referred to as.\
**Defaultable:** Yes\
**Required:** Yes

### form
The hexadecimal form ID for this race.\
**Defaultable:** Yes\
**Required:** Yes

### source
The source plugin for this race. i.e. Fallout4.esm\
**Defaultable:** Yes\
**Required:** Yes

### requiresReset
Indicates if this race's behavior graph needs to be reset between each animation. This is needed for a lot of creatures. False if omitted.\
**Defaultable:** Yes\
**Required:** No\
**Limitations:** true or false

### requiresForceLoop
NOT YET IMPLEMENTED - indicates if this race's behavior graph lacks a looping animation event, and needs to be forced to loop. False if omitted.\
**Defaultable:** Yes\
**Required:** No\
**Limitations:** true or false

### startEvent
The animation event to be used if an ESP-less animation is started on this race. dyn_ActivationLoop if omitted.\
**Defaultable:** Yes\
**Required:** No

### stopEvent
The animation event to be used to stop animations playing on this race. Only needed for races with modified behavior graphs. Nothing if omitted.\
**Defaultable:** Yes\
**Required:** No

### graph
The root animation graph to be used if an ESP-less animation is started on this race, starting from the Data\\Meshes folder. Only needed for races with modified behavior graphs. NAF will attempt to locate the correct graph path if omitted.\
**Defaultable:** Yes\
**Required:** No

## animation

Animations can contain any number of `actor` child nodes. The following attributes can be placed on each `actor` node:

### file
The path to the .hkx file to be used for the actor, starting from the Data/Meshes folder. If omitted, then the `form` and `source` attributes are required. If included, this actor's animation is considered ESP-less.\
**Defaultable:** No\
**Required:** No

### form
The hexadecimal form ID for the idle to be used for the actor.\
**Defaultable:** Yes\
**Required:** Only if `file` is omitted.

### source
The source plugin for the idle to be used for the actor. i.e. Fallout4.esm\
**Defaultable:** Yes\
**Required:** Only if `file` is omitted.

### faceAnim
The ID of the face animation to play on this actor, as defined in a _project file made by the in-game creator.\
**Defaultable:** Yes\
**Required:** No.

### loopFaceAnim
Whether or not to loop the face animation to be played on this actor. If false and the havok animation playing on\
this actor is longer than the face animation, the face animation will pause on its last frame. False by default.\
**Defaultable:** Yes\
**Required:** No.\
**Limitations:** true or false