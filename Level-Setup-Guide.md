# Level Setup Guide

## File organization
![image](https://github.com/user-attachments/assets/6f894b0e-9953-469a-af3a-c58d800689b8)

Mostly self-explanatory. 

![image](https://github.com/user-attachments/assets/7dbb57c8-3974-43d1-bd82-cee4f1261b6c)

Each day has its own folder with a Unity scene, Yarn project, and Yarn script.

## About prefabs
Changing a prefab directly (instead of the instance of the prefab in a scene) will update ALL PREFAB INSTANCES. This will be useful when we update the UI. You don't need to know the details to set up the levels, but if you run into issues or just want to learn more, here's the Unity documentation on prefabs for more info: https://docs.unity3d.com/6000.0/Documentation/Manual/Prefabs.html. 

## Setting up a new level
Delete any GameObjects already in the scene. Drag the LevelPrefab from `Assets/Prefabs` into the scene.

![image](https://github.com/user-attachments/assets/7a5149fa-764e-41f5-98ef-f6a8510406a6)


Attach the Yarn project and make sure the start node has the correct name in the Dialogue System (child of YarnCommands). *Make sure you're modifying the scene you're working on, not the original prefab*

![image](https://github.com/user-attachments/assets/ebf5e12a-84e5-4ac6-81ef-d86e1c800f5b)


### Set up cat in living room
Update the Living Room Canvas *in the scene you are working on* as needed by swapping out the item, resizing and repositioning as needed. Do NOT modify the original prefab -- you can tell whether you're in the scene or the prefab by looking at the hierarchy on the left.

![image](https://github.com/user-attachments/assets/99de283a-9dcc-4414-aef3-41cb6290a973)
![image](https://github.com/user-attachments/assets/ef5a7cc6-a1c9-44dc-83a7-f2bbf8d57143)

## Item inspection
![image](https://github.com/user-attachments/assets/a1d905c3-797c-451a-94ce-41342ec40c45)

![image](https://github.com/user-attachments/assets/bda0e6f2-ff33-4d00-9399-59948d771b12)

In the ItemCanvas, the first level children (ItemState) have Image components for the items and parent the InspectionPoints (more for organization than functionality). You can see a thin green outline representing where the InspectionPoint is. You can change the image if you want a different shape and also make it opaque (change the alpha/A value under Color) while working on it, but just remember to make it transparent again in the end.

If clicking the inspection point should change the image for the item, check "Changes Item State" and drag in the relevant GameObject for the resulting state into "Inspect Image" (I realize this is kinda poorly named); if not, you don't need to worry about those fields.


### Returning item dialogue
Change the dialogue nodes to the ones in the project

![image](https://github.com/user-attachments/assets/f7006367-90c7-4ebd-8532-e1e4154e7f6f)

## Transition cards
TransitionCard is a child of YarnCommands -- the text displayed will be the text that appears at the START of the Unity scene