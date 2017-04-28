Found in `Assets/Workshop/Grid`

The backdrop of the game is the Grid workspace. This is where players drop ship components. 

The grid is a single plane with a repeating texture programatically assigned to visualize each tile. The lower-left side of each tile has a node that designates where a component has been dropped, and allows for tile-snapping.

Further work will be needed when the boundary of the plane is reached. Currently the camera will stop when it reaches the edge, but eventually the grid should be truly 'Endless'. I have a few ideas to do this, either adding another Grid plane, or redrawing a larger grid plane when a boundary is hit. No active work is being done on this area currently.