Found in `/Assets/Game/Ships/Blueprints`. 

See the [Design notes](https://github.com/JerkyTreats/EndlessHorizons/issues/9) for a detailed look into how I approached this feature.

**Currently under active development**

- Blueprint Backend (DONE)
- Blueprint Frontend (UI) (ACTIVE)
- Integration

A ship blueprint is the representation of all the components of a Ship. As you drop a floor tile onto the grid, it is added to the active Blueprint. 

The Blueprint can be saved to and from disk. This means that each component has to be converted into a serializable JSON friendly primitive. This consideration has largely driven the design of the blueprint implementation. The core blueprint functionality is there, and _saving the blueprint to disk_ is the currently active task. 