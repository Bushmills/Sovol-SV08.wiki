The CPU fan runs continuously on 100% power. This is due to a flawed configuration, and easy to fix using the [instructions from this Youtube video](https://www.youtube.com/watch?v=t3RJ5DbOdcs).  
Short version:
Open Klipper web frontend, go to "Machine" configuration menu item, select "printer.cfg" file, create a copy, then got to line 375, where this section can be found:

`[fan_generic fan3] # exhaust fan`  
`pin: PA2`  
`max_power: 1.0`  

replace the whole section against:

`[fan CPUfan]`  
`pin: PA1`  
`kick_start_time: 0.5`  
`max_power: 1.0`  
`min_temp: 0`  
`max_temp: 90`  
`hardware_pwm: true`  
`target_temp: 60`  
`sensor_type: temperature_host`  
`max_speed: 1.0`  
`min_speed: 0`  
`control: pid`  
`pid_Kp: 2`       
`pid_Ki: .5`     
`pid_Kd: 0.25`     
`pid_deriv_time: 5.0`

and press "Save&Restart"
