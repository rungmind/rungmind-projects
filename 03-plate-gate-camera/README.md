# Right plate, wrong car

A gate that reads the plate and still checks the car.

**Step-by-step guide, parts list and safety notes:** https://rungmind.com/projects/gate-plate-camera/

## Safety

The gate box: it has mains voltage inside. Opening it and connecting anything there is the installer's or an electrician's job: switched off at the board, locked off, proven dead with a two-pole tester. Your part is all low voltage and indoors.

Before anything is connected, the installer confirms the gate is safe to open by itself, or from a phone, even when nobody can see it.

Only ever opens. One contact on the OPEN input, in parallel with the existing button. Never the step-by-step input, never a close command, never anything near the photocells, the safety edge, the force setting or the auto-close timer. Never use the photocell terminals as a trigger or "to test".

Opening isn't risk-free: a sliding gate can draw in or shear at its tail end, a swing gate can crush against a wall. The gate's own safety devices (photocells, safety edges, force limit), as the installer fitted and set them, are what protect people while it moves, which is why nobody touches them.

The picture on your phone is not a view of the gate. The AI is not a lock and not a safety device.

Low-voltage side: Shelly indoors only, on a CE plug-in 12 V DC adapter; polarity checked with a meter; SW terminal empty; the box labelled "SELV 12 V only - no mains". Outdoor cables, wall entries and surge protection: the installer or an electrician, to local rules.

## Files (use only the level you are building)

- Level 1: 01 phones (configuration.yaml), 02 scripts, 03 automation
- Level 2: 04 Frigate config, 05 + 06 Mosquitto access list, 07 automation (turn 03 off), 08 open-too-long alert
- Level 3: make the car check in Frigate (Classification > Add Classification; 09 shows the same model, don't paste it too), then 10 + 11 automations (turn 07 off)
- Privacy: 12 recorder exclude (configuration.yaml)
- 04 and 09 are parts of one Frigate config file. For Home Assistant on port 8971 it also needs tls: enabled: false, once. Run Check Configuration after pasting.
