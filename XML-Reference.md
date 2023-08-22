## Terminology

* **Defaultable:** Attributes that are defaultable can be defined in the `defaults` node at the root of an XML file. If a node in the XML file is missing the corresponding attribute, NAF will instead use the value on the `defaults` node.

* **Required:** Nodes/attributes that are required must be present in the XML file in the correct structure (or present on the `defaults` node if the attribute is defaultable), or else NAF will output an error to the log and ignore that XML file.

## How NAF Maps XMLs

Before mapping an XML file, NAF checks if the first node in the file is named one of the following: "animationData", "raceData", "positionData", "morphSetData", "equipmentSetData", "actionData", "animationGroupData", "furnitureData", "positionTreeData", "tagData". If so, it treats that node as the root of the XML file. Otherwise, the file itself is treated as the root.

Once the root is determined, NAF checks all the immediate children of the root to see if they are named any of the following: "race", "animation", "faceAnim", "position", "morphSet", "equipmentSet", "action", "animationGroup", "group", "tree", "tag". For each match, it parses that node as the corresponding type, as noted below. Nodes that don't match are ignored.

## XML Types

* race
* animation
* faceAnim
* position
* morphSet
* equipmentSet
* action
* animationGroup
* group
* tree
* tag