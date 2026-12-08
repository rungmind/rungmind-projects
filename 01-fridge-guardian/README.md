# Fridge Guardian

A plug that watches the fridge and can never switch it off.

**Step-by-step guide, parts list and safety notes:** https://rungmind.com/projects/fridge-guardian/

Read the guide before you paste anything, and replace the example names with your own.
The files are numbered in the order the guide uses them.

## Blueprint (phone alerts without pasting code)

[![Import the blueprint into Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Frungmind%2Frungmind-projects%2Fblob%2Fmain%2F01-fridge-guardian%2Fblueprint_fridge_alerts.yaml)

`blueprint_fridge_alerts.yaml` needs a power meter plug (meter-only if you can, rated for your socket and
fridge, straight into a wall socket: no extension reel, multi-plug or travel adapter), a phone with
the Home Assistant app and one "Date and time" helper. A door contact and a freezer probe are
optional. It only notifies and never switches anything; if your plug has a relay, an app, a schedule
or a power-cut setting can still switch the fridge off (see the guide's safety notes). It does not
include the duty-cycle and weekly checks from the guide.
