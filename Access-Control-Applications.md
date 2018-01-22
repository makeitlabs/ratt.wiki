# Access Control Applications


* Simple AC Power Control 
  - simplest tools which can be controlled simply by gating main AC power
  - knowing when tool is in use (via current sensing) critical for timeout implementation
  - basic tools like saw, drill press, etc.
* Complex AC Power Control
  - equipment that can be controlled by controlling main AC power but which have extra safety/operational concerns
  - e.g. auto lift
* Low level logic integration 
  - gating main AC power not preferred
  - low-level logic signals available internally on the equipment to gate operation
  - e.g. laser cutter, 3D printer, MIG/TIG welder
