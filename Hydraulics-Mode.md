Hydraulics Mode - the same as Weld, but can extend and retract when given a signal with Simple Messager.

#### DO NOT DESTROY A SHIP WITH AN EXTENDING/RETRACTING HYDRAULICS CONSTRAINT. IT _WILL_ CRASH PHYSICS THREAD

#### Settings 
* Compliance - Inverse of stiffness. The closer it's to zero, the more stiff it will be.
* Max Force - The maximum force this constraint can tolerate before it breaks.
* Width - How thick the renderer of this constraint will be. Visual only.
* Extension Distance - Number of blocks it will extend for.
* Extension Speed - Number of blocks it will extend per second. Depends on TPS.
* Channel - Channel name this particular connection will listen for commands. Can be any uft-8 string up to 50 characters

* HitPos Modes - Determines how positions of the constraint will be calculated
  1. Normal - Self explanatory.
  2. Centered On Side - Position will be in center of the face of the hit block.
  3. Centered In Block - Position will be in center of the hit block.

#### Primary Mode
Primary mode will create a connection between 2 points. The connection can be created between ship->world and ship->other ship.