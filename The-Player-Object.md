# The Player Object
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