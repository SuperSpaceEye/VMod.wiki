Rope Mode - creates a rope.

#### Settings
* Compliance - Inverse of stiffness. The closer it's to zero, the more stiff it will be.
* Max Force - The maximum force this constraint can tolerate before it breaks.
* Fixed Distance - If negative, then the length of the connection will be the same as distance between hit positions. If positive, the length of the connection will be the same as the set number.
* Width - How thick the renderer of this constraint will be. Visual only.
* Segments - How many segments the rope will have. Visual only.
* HitPos Modes - Determines how positions of the constraint will be calculated
  1. Normal - Self explanatory.
  2. Centered On Side - Position will be in center of the face of the hit block.
  3. Centered In Block - Position will be in center of the hit block.

#### Primary Mode
Primary mode will create a connection between 2 points. The connection can be created between ship->world and ship->other ship.