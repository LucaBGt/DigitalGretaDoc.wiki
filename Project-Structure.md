# Overview Information

Project Name - Digital Greta Mirror V2
Unity Version - Unity 2020.3.5f1, WebGL Build Target
Uses Mirror Networking, hence the Project Name

# Project Setup
Relevant Folders
- **Fungus** - Dialogue Manager for possible Tutorial Area and Scrapped pre-made Converstation Feature
- **Mirror** - Contains Networking Plugin Files
- **Models** - All 3D Models
- **Pixelplacement** - Contains Surge, a Tweening Addon
- **Prefabs** - Re-Used Prefabs (Most Importantly UI and Player Objects) 
- **Plugins** - Third Party Script Assets
- **Scenes** - Stores all levels
- **Scripts** - Stores all scripts
- **ScriptTemplates** - Stores Templates for specifically Mirror-Based Scripts
- **Shaders** - Custom Shader Graphs and Shaders
- **Sprites** - Stores all 2D Assets
- **ThirdParty** - Third Party Models/Materials
- **UI** - Contains all Button Graphics
- **Vendors** - Stores Scriptable Objects that contain vendor information (Unused since implementation of Door Objects instead of vendor tents.)

# Relevant Scenes
**Scenes/NetworkTest** - Testing Grounds for New Features
**Scenes/Debug/TestScene** - Original "Schillerplatz" Scene imported from an earlier project

# Important Objects

- **Door**: Base for all other Door Objects
- **NetworkManager**: Manages all Network Objects in a Scene
- **2DPlayer**: The current PlayerObject, although this may be changed in the future.
- **Target**: The red "target" cross spawned by the player