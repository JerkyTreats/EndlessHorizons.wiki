Found in `Assets/Game/Ships/Components`

Ship components represent the building blocks of the Ship. The intent is for the user to see a list of components in a UI panel, and drag those components onto the grid. There are several types of components planned `[Tiles, Doors, Equipment, Rooms]` and more will be necessary as the game develops. 

Currently, only floor "Tiles" are currently implemented. The other types are in the code, mostly as placeholders. Tiles are being done first to act as a vertical slice of the component feature as interdependent features are being actively implemented.

The component data are represented as JSON files. On `GameInitialization`, each component JSON file is found and deserialized into usable objects, which is then accessed from a `ComponentRepository`. See `Assets/Game/Ships/Components/ComponentRepository.cs`