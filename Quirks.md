* Some strange configuration related to PATH was found in /etc/profile, which I described [here](https://github.com/adepssimius/everything-sovol-sv08/issues/6).

* It seems that X and Y steps aren't well calibrated. A 30 cm ruler test print with centimeter marks wasn't 300, but 298 mm long, identical for both X and Y direction.

* WiFI doesn't work well for me. gcode uploads directly from OrcaSlicer would sometimes hang at about 40%, while latency of the SV08 went up. Never seen seen this when connecting with Ethernet, which is what I prefer to do anyways.

* Interesting problem with timelapse when "Park Toolhead", which drives toolshead to a corner before taking a snapshot between layers, is enabled: Printer tries to drive to a position which it mechanically can't, then fails to return to proper object position, presumably as a result of belt skipping. I'll, for now, disable "Park Toolhead" option.

* /etc/rc.local - executed during boot - changes to /home/sovol/klipper directory, where it executed "make flash". But, the Makefile in that directory doesn't have any entry for flash.

