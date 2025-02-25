# How to log properly and what to do with logs.

## 1. All logging code will often be found in robotInit.

There are many different types of logs, simple data logs straight from the roboRIO, CTRE logs for Phoenix motors, and even logs through [URCL](https://github.com/Mechanical-Advantage/URCL) for REV Robotics motors.

All of the code initializing this logging will often be found in robotInit, unless otherwise put somewhere specific. This means, that on deploy, the robot will begin logging all of the data that you tell it to log in robotInit.

## 2. How to properly obtain each type of log.

### A. General Logs

This includes things like, robot position, voltage supplied to motors, joystick data, etc.

1. After running the robot doing the thing you want to log, make sure you are connected to the robot.

2. Open DataLogManager and make sure it is updated to the latest version.

3. Click the "connect" button and make sure that the team number is "4085" and the username is "lvuser", the password is meant to be left blank.

4. Afterwards, you may see files listed as "FRC_(date)_(time).wpilog". Make sure to select the appropriate file to view for logging. (If you want to see the latest log, select the last file at the bottom.)

5. After selecting the file, make sure the download folder is set to the proper place (in the designated logging USB for easier tracking of downloaded logs) and make sure to unselect "Delete After Download" as the roboRIO will automatically delete older logs, and to prevent any download issues.

6. Click download and wait for the download to finish.

7. After the log is finished downloading, open AdvantageScope and verify it's updated to the latest version.

8. In AdvantageScope, click file, then open log, then select the file that you downloaded from DataLogManager in the folder on the USB you designated the log(s) to.

9. Done! Now you can view all the data in the log and use said information to improve your robot. Happy Logging!

### B. CTRE Logs

TBD

1. After running the robot doing the thing you want to log, make sure you are connected to the robot.

2. Open PhoenixTunerX and enter into the "Enter a Team # or IP:" field the following, "10.40.85.2"

3. Afterwards, as long as the robot is on and you're still connected, you should be able to see all the motors and other devices on the robot in the Devices section.

4. Then, go to the tools tab by clicking the 3 lines in the top left and clicking Tools.

5. Then open the Log Extractor in the top row. 

6. You should see a display similar to DataLogManager, on the left you should be able to see your logs on the roboRIO.

7. Make sure to select the appropriate files to view for logging. For CTRE logs, make sure to **select the top two** logs as they are connected.

8. After selecting the files, make sure the download folder is set to the proper place (in the designated logging USB for easier tracking of downloaded logs) and make sure to unselect "Delete After Download" as the roboRIO will automatically delete older logs, and to prevent any download issues.

9. After the logs are done downloading, you should see them in the "QUEUED FOR CONVERSION" section on the right. 

10. To properly convert the logs to be readable by AdvantageScope, make sure you set the Output Type to wpilog and set the Output Directory to a DIFFERENT FOLDER than the one where you keep all your other logs, as these will be the logs that you put into AdvantageScope.

11. Convert the logs and wait for them to complete.

12. Once the logs are completed, open AdvantageScope and verify it is updated to the latest version.

13. In AdvantageScope, select file, then open log, then select the file that you downloaded from Phoenix Tuner X in the folder on the USB you designated the log(s) to.

14. Done! Now you can view all the data in the log and use said information to improve your robot. Happy Logging!

### C. Rev Logs

***

TBD


***
> 