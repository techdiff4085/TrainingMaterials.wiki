# Notes on past problems

### Deployed code is successful, but the autonomous options are not updated on the SmartDashboard and Shuffleboard.

The actual root cause of the issue is unknown, but we know we can delete the folder on that laptop and re-pull the entire codebase. Of course, this assumes the code is already in a github repo. 

### A motor doesn't move

After verifying it's not a mechanical nor electrical issue, please make sure you are only instantiating a subsystem once throughout the code. If you create multiple instances, you may not be setting speed on the instance that actually controls the motor. 



