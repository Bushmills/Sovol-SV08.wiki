Connector for external HDMI touchscreens seems to be rather device agnostic. Instead of the screens available from vendor, I use a generic 7" capacitive touchscreen for about 30€ - video signal coming from HDMI port on printer, touch events sent back to a printer USB port which also powers the screen.  
Connecting it was all it took. No additional configuration was needed.

Screen will need some integration with probably a lid spacer, as it's currently just lying on top of the printer.

Display is currently again available for a price around or below 30€, for example
[this one here](https://de.aliexpress.com/item/1005007805675272.html).  
Careful, there are IPS and TN display, touch and no touch, listed. I got me the IPS+touch version, which at time of writing is a tad below 27€. HDMI cable from printer to display for video, USB cable from printer to display for power and touch events).

Screen contents are rotated by 180°, therefore may the display connectors be on the wrong side. That's the result of a configuration setting in the Xorg config.

In version 2.4.6 of firmware, these setting are found in the file /etc/X11/xorg.conf.d/01-dbbian-defaults.conf:


``Section "Monitor"``  
``  Identifier    "Monitor0"``  
``  Option        "DPMS" "true"``  
``EndSection``  

`` Section "ServerFlags"  
``      	Option			"BlankTime" "0"  
``      	Option			"StandbyTime" "0"  
``      	Option			"SuspendTime" "0"  
``        Option			"OffTime" "0"  
`` EndSection  
``  
`` Section "Device"  
``        Identifier "default"  
``        Driver "fbdev"  
`` #        Option "Rotate" "UD"	# "CW" (clockwise, 90 degrees), "UD" (upside down, 180 degrees) and ``"CCW" (counter clockwise, 270 degrees)  
`` EndSection  
``  
`` Section "InputClass"  
``    Identifier "touchscreen catchall"  
``    MatchIsTouchscreen "on"  
`` #    Option "CalibrationMatrix" "-1 0 1 0 -1 1 0 0 1"  
`` EndSection  

As shown above is the display set to no rotation, due to the "Rotate" option line being commented out. The CalibrationMatrix line undoes rotation of touch screen input.
