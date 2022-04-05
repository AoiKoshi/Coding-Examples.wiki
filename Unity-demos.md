Systems & mechanics designed and implemented in C# using the Unity Engine.

## Advanced Third Person Controller
This TPC was built from the ground up to offer flexible movement parameters and expandability through class "controller modules". The aim was to have a third person character controller on par in functionality with the Third Person Controller template in Unreal Engine, and in some ways exceed it. Here are some of the features it offers:
* -Uses the new Unity Input system (support for keyboard/mouse & controller)
* -360* Locomotion
* -Smooth Cinemachine camera
* -Slope acceleration/deceleration
* -Coyote jump system (like in the Mario games, allows players to hit the jump button for a brief period after walking off an edge)
* -Classic 3D Zelda style auto-jump off ledges
* -Air time
* -Sprint with acceleration
* -Short/Long vaulting (animations a WIP)
* -Foot Inverse Kinematics module (can be enabled/disabled depending on desired performance target)
* -Fully adjustable movement parameters (i.e., speed, jump force, enable sprinting)

## RPG Systems (WIP)
A demo featuring a bunch of systems found in (J)RPGs, such as:
* -Party system (Add/remove party members)
* -Stat & ability sheets for players, party members and NPCs
* -Skills & magic
* -Status conditions
* -XP system
* -Categorised inventory system
* -Health & MP
* -Restorative items
* -Equippable weapons and accessories

## Multiplayer (Unity Netcode)
A demo showcasing a multiplayer lobby system built using the preview release of Unity's new Netcode. It allows for up to 8 players to join using custom names and load into a basic scene where they can run around.

## Miscellaneous
* -UI Animation scripts
* -In-game debug console implementation
* -Real-time FPS counter showing min, max and average frames over a period (enable via debug console)