It seems that some users had problems setting up time zone properly, evident from [sovol forum](https://forum.sovol3d.com/t/time-incorrect-on-5-inch-display-sv08/5509/23)

Not doing so results in time displayed as UTC on an additional screen connected to the printer's HDMI port.

According Sovol, there is no way right now to change it - which is drivel: as the installed OS is Debian based, timezone can be changed as it's done on a Debian system.

Log into the printer with ssh:  
`ssh sovol@<printer_name_or_address>`    (passwd: sovol)

become root:  
`sudo sh`

change timezone:  
`dpkg-reconfigure tzdata`
