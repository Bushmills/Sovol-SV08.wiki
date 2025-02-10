In the network from which the SV08 is fed are also installations of Node-RED and an MQTT broker (mosquitto). Wanting to control the printer through these, and obtaining information from it is therefore suggesting itself.

As far is the main LED controlled remotely, and the display backlight can be at least set to predefined colors. No printer events, like print bed heater turned on or off have been translated into changing display colors yet, but that'll be along the line.

As it is easy to let Node-RED respond to any received MQTT messages, by extension can the printer be controlled through those too.

Changes to printer setup and additions to Node-RED in order to control the printer are described on these pages.

* Control brightness of SV08 main LED from a Node-RED flow:
[remote control: main led](main_led)

* control colours of SV08 display backlight from a Node-RED flow: [remote control: display backlight color](display_backlight)

