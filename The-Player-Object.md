This is the object spawned in by the NetworkManager. In older Versions, the NetworkManager spawned in only one object with different parts (character creation), but this has been swapped in favor of pre-made characters. This prefab object should be finalized and afterwards cloned with visual changes for the different characters.

## The Player Child Objects:
- 3D: Contains the 3D Model of the player that is culled after a certain distance.
- 2D: Contains the 2D Model of the player that is culled after a certain distance.
- UI: Contains all Player Specific UI.
    - Floating Info: The Data of the Player ("Username") floating above the player. Set by the _PlayerScript_.
    - Controls: The Buttons for the Player controls (Turning, Menu, etc.)
- Gameplay
    - CM behind: The Virtual Camera that places the camera behind the player.

## Player Components
- LOD Group: Manages the Object's Visuals depending on Camera Distance.
- NetworkIdentity: A Mirror Networking component that registers the object with the NetworkManager (**must never be removed**).
- NetworkTransform: A Mirror Networking component that tracks the object's position, rotation and scale.
- PlayerScript: All Player Logic

## PlayerScript: (Note: All functions are documented in the code itself. There might be some leftovers from the character creation system, which has been replaced.)
