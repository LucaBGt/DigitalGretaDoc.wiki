# Important Gameplay Elements:

1. [Player Object](https://github.com/LucaBGt/DigitalGretaDoc/wiki/The-Player-Object)
2. [Interactables](#interactables)

## Interactables

**Interactables** are a type of object, an **Interactable** is an abstract class that just contains a virtual functions, and all Objects that have components that are based on the Interactable class **must** be tagged with "Interactable". The Player Object, when its internal state is set to "looking around", shoots a raycast to where the player last clicked. If the raycast connects to an object of the tag "Interactable", the script can assume the hit object has a component of the "Interactable" type and execute the override function.

Objects inheriting from Interactables are for example **Doors** and **Seats**.