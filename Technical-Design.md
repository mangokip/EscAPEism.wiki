# Software / Tools 
- C++
- Unreal Engine 5
- Aseprite
- Blender
- OpenMGT

For Windows 10/11

# Scene State Diagram
![image](https://github.com/user-attachments/assets/0f49ac3b-1a74-41c8-9b2d-db860818ea08)

# Game Object / Component Diagrams
## Main Menu
![image](https://github.com/user-attachments/assets/9ca1f820-1a76-459f-be58-9b6444bbd619)

## Main Level / Game

## End Screen
![image](https://github.com/user-attachments/assets/ea664741-cf83-4c15-b498-fd0df578f453)

# Game Object List
## **Player (Prefab)**:

This is Earl, the Orangutan that you are playing as.

`Player Tag`

Required Components:
- Transform
- Rigid Body
- Collider
- User Input
- Player Collisions
- Life Count
- Audio Source

Related GOs:
- Children -> Main Camera, Texture Mesh
- Associations -> Canvas, Level Manager

## **Earl Texture Mesh**:

This is the texture mesh used for Earl's model.
Required Components:
- Transform
- Mesh
- Animator

Related GOs:
- Parent -> Player

## **Main Camera**:

Third person POV for Earl.

Required Components:
- Transform
- Camera
- Audio Listener

Related GOs:
- Player

## **Platforms (Prefab)**:

What the player has to traverse by jumping / standing on. Varied in shape and size / movement

`Ground Tag`

Required Components:
- Transform
- Animator
- Collider
- Texture Mesh

## **End Door (Prefab)**:

A door at the end of the main level that signifies the end.

`Goal Tag`

Required Components:
- Transform
- End Door Collision
- Collider
- Animator
- Texture Mesh

## **Canvas**:

GUI Functionality

Required Components:
- Canvas
- Rectangle Transform
- GUI Label
- GUI Image

Related GOs:
- Associations -> Main Camera

## **Pause Menu**:

GUI for pausing.

Required Components:
- GUI Image
- GUI Button

Related GOs:
- Parent -> Canvas

## **Main Level Scene**:

`Level Management Tag`

The main overarching level of the demo that the player is traversing through.

Required Components: 
- Level Manager
- Pause Menu

Related GOs:
- Associations -> Canvas

## **Ending Cutscene**:

`Scene Management Tag`

Triggered when the player reaches the End Door and opens it.

Required Components:
- End Cutscene Manager

## **Game Over Screen**:

`Scene Management Tag`

Triggers when the player dies after having 0 lives left.

Required Components:
- Game Over Manager

## **Settings Menu**:

`Scene Management Tag`

Shows various options for the player to toggle.

Required Components:
- Settings Manager

## **Main Menu**

`Scene Management Tag`

Handles all interactions with the main menu screen.

Required Components:
- Main Menu Manager

