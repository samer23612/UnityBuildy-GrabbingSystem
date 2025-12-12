# UnityBuildy-GrabbingSystem
This project helps you build a modular construction system in Unity3D using C#

This system adds a lightweight and flexible base-building mechanic to a first-person Unity game.
Players can toggle a dedicated build mode, preview structures using a transparent “ghost” object,
rotate them, snap them to a grid, place them in the world, and delete previously placed objects.

The system is modular, easy to extend, and compatible with the Unity New Input System.


--------------------------------------------------
FEATURES
--------------------------------------------------

• Build Mode (B)
  - Switch between gameplay and building mode.
  - Automatically disables object grabbing.

• Ghost Preview
  - Transparent preview of the selected piece.
  - Snaps to a configurable grid.
  - Aligns to surface normals.
  - Updates position and rotation in real time.

• Rotation Controls
  - Q / R → rotate around Y-axis
  - Z / X → rotate around X-axis
  - Rotation step is customizable (15° or 90°).

• Prefab Selection
  - Press 1 / 2 / 3 to switch building pieces.

• Placement
  - Left-click places the object at the ghost location.

• Deletion System
  - Right-click removes placed pieces tagged as "BuildPiece".

• Layer-Based Building Rules
  - Objects can only be placed on surfaces included in a LayerMask.


--------------------------------------------------
SETUP INSTRUCTIONS
--------------------------------------------------

1. Add the Script
   Place BaseBuildingSystem.cs in your project and attach it to your Player or Player Camera.

2. Assign Inspector References
   - Player Camera: your FPS camera
   - Build Mask: layers where building is allowed (e.g., BuildSurface)
   - Building Prefabs: your buildable prefabs
   - Ghost Material: a transparent preview material

3. Prepare Prefabs
   Each prefab should contain:
   - Renderer
   - Collider
   - Optional: Rigidbody (usually removed for static buildings)

4. Configure Build Surfaces
   - Create a layer called BuildSurface
   - Assign it to floors or platforms
   - Add it to the buildMask in the script


--------------------------------------------------
CONTROLS
--------------------------------------------------

Enter/Exit Build Mode ............  B

Place Object ...................... Left Click

Delete Object ..................... Right Click

Select Prefab 1 ................... 1

Select Prefab 2 ................... 2

Select Prefab 3 ................... 3

Rotate Y-axis Left ...............  Q

Rotate Y-axis Right ..............  R

Rotate X-axis Forward ............  Z

Rotate X-axis Backward ...........  X


--------------------------------------------------
HOW IT WORKS
--------------------------------------------------

• Ghost Instance
  A transparent duplicate of the selected prefab appears during build mode.
  Colliders are disabled, and the ghost follows the player's aim using a raycast.

• Grid Snapping
  Each axis is rounded using:
     Mathf.Round(value / gridSize) * gridSize

• Placement
  Instantiates the real prefab at the ghost's position/rotation.

• Deletion
  A raycast checks for an object tagged "BuildPiece" and destroys it.
