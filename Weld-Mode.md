Weld Mode creates a Weld - a strong connection between two objects that fixes them in place relative to each other.

#### Settings
* Compliance - Inverse of stiffness. The closer it's to zero, the more stiff it will be.
* Max Force - The maximum force this constraint can tolerate before it breaks.
* Width - How thick the renderer of this constraint will be. Visual only.
* Fixed Distance - If negative, then the length of the connection will be the same as distance between hit positions. If positive, the length of the connection will be the same as the set number.

* HitPos Modes - Determines how positions of the constraint will be calculated
  1. Normal - Self explanatory.
  2. Centered On Side - Position will be in center of the face of the hit block.
  3. Centered In Block - Position will be in center of the hit block.

#### Primary mode
Primary mode will create a connection between 2 points. The connection can be created between ship->world and ship->other ship.

#### Secondary mode
First position should be on the ship. It will teleport that ship to the second position that the player chooses. 
1. First click chooses what ship to weld. After it, a ghost projection of the ship will follow to where the player looks at.
2. Second click chooses to what position ship will be welded. After it, use mouse scroll to tune the rotation the ship will have after Welding.
3. Third click finalizes the selection.