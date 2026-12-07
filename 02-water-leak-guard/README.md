# Water Leak Guard

A leak sensor and a valve that act before the floor floods.

**Step-by-step guide, parts list and safety notes:** https://rungmind.com/projects/water-leak-guard/

## Safety

Water and electricity: If water reaches a socket, an extension cord or a plugged-in appliance, don't touch it and don't step into the water. Switch that circuit off at the board only if you can reach the board from a dry place. If you can't, stay out and call an electrician. If the RCD trips, don't keep switching it back on. Anything that got wet gets checked before it is used again.

The valve: A plumber fits it, on your side of the water meter. A leak valve limits damage; it does not replace knowing where your main stopcock is. It never opens by itself; a person opens it after the fix.

Who does what: plumber for pipe work; electrician for any mains wiring. The sockets these parts plug into: on a 30 mA RCD in Europe, a GFCI in the US. Not sure yours are? Ask an electrician.

Placement: Speaker, adapters, the Home Assistant host and the router are plugged in above floor level, above where water could reach, never on the floor of a sink cabinet.

## Files (use only the level you are building)

- Level 1: 01, 02, 03 automations
- Level 2: 04 phones (configuration.yaml), 05 ladder (scripts.yaml), 06 automation (then turn 01 off)
- Level 3: 07 valve close (scripts.yaml), 08 automation
- Optional pump: 09, 10 automations
- Replace every YOUR_ name with your own. Run Check Configuration after pasting.
