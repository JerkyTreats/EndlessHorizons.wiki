Found in `Assets/Workshop/UI`

Endless Horizons uses the Unity provided `Canvas` to drive the UI. The Canvas is programmatically generated, from creating the root canvas object to spawning each individual UI element. Mostly tutorial level stuff here. 

The only advanced thing going on here is the drag-and-drop functionality. The Unity UI space does not really exist in World Space, so getting the coordinates from UI space, translating them to the corresponding World Space, and updating the position required a bit of fancy work. See `Assets/Workshop/UI/Inventory/Item/PlacementHandler.cs` 