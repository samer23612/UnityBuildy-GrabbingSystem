# UnityBuildy-GrabbingSystem
This project helps you build a modular construction system in Unity3D using C#

This project implements a simple and flexible Base building system for a first-person Unity game.  
Players can enter a building mode, preview structures with a transparent "ghost" object, rotate them, snap them to a grid, and place them in the world.

The system is built to be modular, extensible, and compatible with the **Unity New Input System**.

---
Features

- Build Mode Toggle (B key)
  - Switch between normal gameplay and building mode.
  - Automatically disables object grabbing while building.

- Ghost Preview
  - A transparent preview of the selected building piece.
  - Snaps to a configurable world grid.
  - Aligns to the surface normal of the object you’re aiming at.
  - Updates position and rotation in real time.

- Rotation Controls
  - Rotate preview object using:
    - Q / R → rotate around Y-axis
    - Z / X → rotate around X-axis
  - Rotation step is configurable (e.g., 15° or 90°).

- Piece Selection
  - Press 1 / 2 / 3 to switch building prefabs.
  - Each prefab is placed at ghost location using left-click.

- Placement
  - Left-click places the selected building prefab in the world.
  - Builds only on layers defined by a `LayerMask`.

---

Setup Instructions

1. Add the Script
Place the script BaseBuildingSystem.cs anywhere in your project, then attach it to your Player or Player Camera object.

2. Assign References
In the Inspector:

- Player Camera: drag your FPS camera.
- Build Mask: select which layers you want to build on  
  (e.g., floors, platforms, or a “BuildSurface” layer).
- Building Prefabs: insert your buildable objects (walls, floors, boxes).
- Ghost Material: assign a transparent material for the preview object.

3. Prepare Your Building Prefabs
Each prefab should have:
- A `Renderer` (for ghost material)
- A `Collider` (for placement accuracy)
- *Optional:* Rigidbody (usually disabled / removed for static buildings)

4. Configure Surfaces
Any object you want to build on must be on a layer included in **Build Mask**.

Example:
- Create a layer named BuildSurface
- Assign it to floors, foundations, or terrain
- Add it to the script's LayerMask

---

Controls

| Action | Key |
|--------|------|
| Enter/Exit Build Mode | B |
| Place object | Left Click |
| Select prefab 1 | 1 |
| Select prefab 2 | 2 |
| Select prefab 3 | 3 |
| Rotate Y-axis left | Q |
| Rotate Y-axis right | R |
| Rotate X-axis forward | Z |
| Rotate X-axis backward | X |

You can change or expand these easily inside `HandleRotation()`.

---

How It Works

### Ghost Instance
When build mode is active, the script spawns a transparent clone of the current prefab.  
Colliders are disabled, and the ghost follows the player's aim using a raycast.

Grid Snapping
Every placement position is rounded using:

Mathf.Round(value / gridSize) * gridSize
