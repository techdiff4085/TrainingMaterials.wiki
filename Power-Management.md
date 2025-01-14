# Robot Power Management
This page contains good reference material for the power management of our robot. 

The key to avoiding a brownout condition is to proactively plan for the current draw of your robot. The best way to do this is to create some form of power budget. 

# roboRIO Brownout and Understanding Current Draw
https://docs.wpilib.org/en/stable/docs/software/roborio-info/roborio-brownouts.html

# Identifying Brownouts
https://docs.wpilib.org/en/stable/docs/software/roborio-info/roborio-brownouts.html#identifying-brownouts

# Drive Station Log Viewer
The driver station log viewer can be used to see the volts used by each device. This is where the brownout details are shown. After you open the log file, click on the date & time of the robot practice or match. The log details will appear on the right side.
![](https://github.com/techdiff4085/TrainingMaterials/blob/main/Pictures/DriverStationViewLog.jpg)

![](https://github.com/techdiff4085/TrainingMaterials/blob/main/Pictures/DriverStationViewLog2.jpg)

# Power Management In Code
If power of a device must be monitored or limited in code, please review this page for status information available to the programming team. 
https://docs.wpilib.org/en/stable/docs/software/can-devices/power-distribution-module.html