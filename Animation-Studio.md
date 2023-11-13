# Quick Start

## Introduction
The NAF Animation Studio is a powerful tool for creating animations right inside the game. To access it, open the NAF Menu and select Creator, then create a new Body Animation, select the new animation & select Open in Animation Studio. When you first open it up, you'll see a collection of green nodes that track the positions of the target actor's bones. Clicking on any of these nodes will show the gizmo for that bone, allowing you to move & rotate it. On the bottom of the screen is the animation timeline. You can click & drag the scrubber to change which point in the animation's timeline you're working on.

## The Timeline
Once you move or rotate a bone, you'll notice a keyframe pop up on the timeline. The timeline shows keyframes only for the currently selected bone. With more than one keyframe on a timeline, the animation system will smoothly blend between them. Keep in mind that keyframes control both position & rotation, even if you only change one of the two. This may be changed in the future to allow more flexibility.

## Options Menu
While in the Animation Studio, opening the NAF Menu (via your configured hotkey or with the `cgf "NAF.ToggleMenu"` console command) will bring up the options menu. Here, all animatable nodes will be listed and can be toggled between visible/invisible. On the side panel, a few important options are listed - `Save Changes`, `Bake Animation(s)`, `Package Animations(s)`, `Manage IK Chains`, and `Select Target`\
\
`Save Changes` will save the project to the Data/NAF folder.\
\
`Bake Animation(s)` will save shareable version(s) of the active animation(s) to the Data/NAF folder.\
\
`Package Animation(s)` will bake and save the active animation(s) to a shareable single file in the Data/NAF folder, which is automatically recognized as a position by NAF. When choosing this option, you can set the Position ID & choose whether or not to restrict genders. If restrict genders is turned on, the resulting position will be restricted to the genders of the current actors, otherwise the resulting position will be available for any combination of genders.\
**Important**: When you select `Bake Animation(s)` or `Package Animation(s)`, the currently enabled IK chains will affect the final result. If your animation depends on an IK chain, make sure it is enabled before baking or packaging.\
\
`Manage IK Chains` will list all available IK Chains which can be toggled between enabled/disabled, and have their target parented (more on that below). By default, all IK Chains will start off as disabled.\
\
`Select Target` will let you choose which actor you are currently editing when working on a multi-character animation (more on that below).\
\
Note: Even if you exit the Animation Studio without selecting `Save Changes`, any changes made will be stored in memory, so you can go back into the Creator menu and select Save Project to save the changes to the Data/NAF folder. If you've made a change you don't want to keep, you can re-load the project using the `Load Project` option.

## Multi-Character Animations
The NAF Animation Studio supports paired multi-character animations. To setup a multi-character animation, first gather all the actors you want to be part of the animation. Then, open the NAF Menu and select Creator. Create a Body Animation for each actor, and ensure that they all have the same duration. Then, in the Creator menu, select `[*] Setup Multi-Actor Studio Instance`. Set the number of actors, then choose each actor & the corresponding animation, then select Confirm.

## IK Nodes
You might notice some nodes look a bit different than others, these are special IK nodes. IK stands for Inverse Kinematics, which allows you to directly change the position of the hands/feet, and IK will calculate the corresponding rotation of the arms and legs. Nodes with a line through them are IK Poles, which control the orientation of the midpoint (elbows/knees). Whereas nodes that look like a spider are IK Effectors, which control the target position & rotation of the IK chain.

## IK Target Parenting
IK Chains can have their effector (aka target) attached to any bone of any actor involved in the animation. By default, an effector is attached to the actor's root. This mean that if you have positioned the effector already before attaching it to a bone, its position may change.\
\
IK Target Parenting is most useful for when you may want an actor's hand to stay placed on the surface of another actor when one or both of them are moving. This feature allows the hand to stay perfectly placed with no additional animation work.\
\
Note: Due to how the animation system works, IK Target Parenting has some limitations:\
(1) Attaching to Other Chains - If you attach an effector to a bone controlled by a different effector, the results may be unstable. It is recommended to only parent to non-IK bones.\
(2) Dependency Loops - If you attempt to attach an effector to a bone that's being controlled by that same effector, it will result in a dependency loop, causing an unpredictable IK result.\
(3) OCBP - If you attach an effector to a bone being controlled by the OCBP mod, the effector might use the OCBP position instead of the animated position due to how OCBP's threading works.\
(#1 and #3 are considered bugs and I will try to fix them over time, but #2 is impossible to fix.)

# Keybinds

`R` - Change Gizmo to Rotate Mode\
`T` - Change Gizmo to Move Mode\
`Click Keyframe` - Select Keyframe (The currently selected keyframe will have a cross through it.)\
`Hold & Drag Keyframe` - Move Keyframe\
`Ctrl + C` - Copy Selected Keyframe (Copy is created one frame to the right. If the frame to the right is taken, the copy won't happen.)\
`Delete` - Delete Selected Keyframe\
`Ctrl + Z` - Undo Edit\
`Ctrl + Y` - Redo Edit

`W` - Move Camera Forward\
`A` - Move Camera Left\
`S` - Move Camera Backward\
`D` - Move Camera Right\
`Q` - Move Camera Up\
`E` - Move Camera Down\
`Up Arrow` - Rotate Camera Up\
`Left Arrow` - Rotate Camera Left\
`Down Arrow` - Rotate Camera Down\
`Right Arrow` - Rotate Camera Right\
`Alt + Move Camera` - Horizontally Track the Selected Node

**Added in v0.8.10:**\
`Ctrl + [` - Make Nodes 5% Smaller\
`Ctrl + ]` - Make Nodes 5% Larger