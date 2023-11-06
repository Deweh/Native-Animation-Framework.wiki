# Quick Start

## Introduction
The NAF Animation Studio is a powerful tool for creating animations right inside the game. To access it, open the NAF Menu and select Creator, then create a new Body Animation, select the new animation & select Open in Animation Studio. When you first open it up, you'll see a collection of green nodes that track the positions of the target actor's bones. Clicking on any of these nodes will show the gizmo for that bone, allowing you to move & rotate it. On the bottom of the screen is the animation timeline. You can click & drag the scrubber to change which point in the animation's timeline you're working on.

## The Timeline
Once you move or rotate a bone, you'll notice a keyframe pop up on the timeline. The timeline shows keyframes only for the currently selected bone. With more than one keyframe on a timeline, the animation system will smoothly blend between them. Keep in mind that keyframes control both position & rotation, even if you only change one of the two. This may be changed in the future to allow more flexibility.

## Options Menu
While in the Animation Studio, opening the NAF Menu (via your configured hotkey or with the `cgf "NAF.ToggleMenu"` console command) will bring up the options menu. Here, all animatable nodes will be listed and can be toggled between visible/invisible. Choosing [Manage IK Chains] at the top will list all available IK Chains which can be toggled between enabled/disabled. By default, all IK Chains will start off as disabled. To the left of the menu are two options - `Save Changes` and `Bake Animation`. `Save Changes` will save the project to the Data/NAF folder. `Bake Animation` will save a shareable version of the animation to the Data/NAF folder. **Important**: When you select `Bake Animation`, the currently enabled IK chains will affect the final result. If your animation depends on an IK chain, make sure it is enabled before baking.

Note: Even if you exit the Animation Studio without selecting `Save Changes`, any changes made will be stored in memory, so you can go back into the Creator menu and select Save Project to save the changes to the Data/NAF folder. If you've made a change you don't want to keep, you can re-load the project using the `Load Project` option.

## IK Nodes
You might notice some nodes look a bit different than others, these are special IK nodes. IK stands for Inverse Kinematics, which allows you to directly change the position of the hands/feet, and IK will calculate the corresponding rotation of the arms and legs. Nodes with a line through them are IK Poles, which control the orientation of the midpoint (elbows/knees). Whereas nodes that look like a spider are IK Effectors, which control the target position & rotation of the IK chain.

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

**Coming in v0.8.10:**\
`Ctrl + [` - Make Nodes 5% Smaller\
`Ctrl + ]` - Make Nodes 5% Larger