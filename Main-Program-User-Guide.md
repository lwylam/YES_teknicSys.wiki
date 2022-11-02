The _teknicsys.exe_ is a cmd program that controls the YES CDPR. Should there be any changes in the source code, please compile before running the .exe execution file.

### Before Running the Program
Check the followings:
* if _model.json_ is available and valid (Please find the file definition at [Define model.json](https://github.com/lwylam/YES_teknicSys/wiki/Define-model.json))
* if the EE gripper is powered, and if COM port no. is correct in the program
* if the nano Arduino for linear rail brakes is connected,and if COM port no. is correct in the program
* if _ASD-A2-E_trial2_ is opened and in running status (ie. ADS is opened)
* if the Teknic motors are connected (Can check if ClearView can find all motors, but do remember to close this program before running _teknicsys.exe_)

### Start the Cmd Program
Open any cmd (personal preference on _Developer Command Prompt for VS_) in the same location as the _teknicsys.exe_, ie. the _YES_teknicSys_ folder. Type `teknicsys.exe` then ENTER. The program should start reading the _model.json_, establish communications with the gripper and linear rails and brakes, and search of the Teknic motors. Upon success, the program should read

`Motor network available. Pick from menu for the next action:`,

with a list of possible actions. This indicates the program is ready for next section of operations. If not, please read the error prompts and fix it accordingly.

### Initialization
Type in the corresponding letter for an intended operation.

t - Tighten cables with Torque mode
- The reference torque percentage is set in "targetTorque" in _model.json_. Note that -ve implies a tightening direction.
- Each of the 8 motors will run at velocity mode until the desired torque is reached. Motors will run at reversed velocity if measured torque is too large.
- Recommended to type in "ttttttttttttttttttttttt" (ie. lots of "t"-s) so that all the motors will loop through the process until the cables are tightened enough.
- Run this command to tighten all cables evenly (for multiple times).
- Note that this command does not update the motor counts.

y - Loose the cables
- Revised version of "t" command to loosen the cables. (Further details please refer to "t" command above)
- Default releasing torque is +1%.

h - Move to Home
- Move all motors to their internal motor counter "zero".
- __WARNING!__ This command runs the motors __without__ trajectory planning. Use this command only when the robot is near home position and to make sure all motors are at the "zero position".

8 - Manually adjust cable lengths
- This command is used to adjust a motor individually. The sub-menu is accessed by first enter the motor ID (ie. 0 to 7), then ENTER.
- 'a' and 'd' for increase and decrease the cable length respectively.
- 'i' for reading the motor counter
- 'h' for going to the motor counter zero, ie. homing. This can be used to restore the cable robot to home position after crash, motor to motor, as long as the motors' power is never cut off during crash.
- 'b' for exiting "8" command, and back to the initialization menu.
- any other keys to deselect the current motor. Numbers can then be entered to select another motor.

l - Linear rail motions **(Currently not implemented)**
- This command is used to adjust the linear rails individually. The sub-menu is accessed by first enter the rail ID (ie. 0 to 3), then ENTER.
- 'a' and 'd' for increase and decrease the cable length respectively.
- 'i' for reading the motor counter
- 'h' for going to the motor counter zero, ie. homing.
- 'b' for exiting "l" command, and back to the initialization menu.
- any other keys to stop the linear rail from current motion.

u - Update position from external _lastPos.txt_ file
- Read the _lastPos.txt_ file and update the `robot.in[]` array. The motor counters will be updated accordingly.
- Please use Leica to find the current position, then update the _lastPos.txt_ and save it before running this command.
- __IMPORTANT!__ Always run this command before proceeding to next section, or else the system will act as if EE current position as "0,0,0,0,0,0".

r - Rotate EE from current position to zero rotation
- Use this command after "u" command to quickly level the end-effector. If leveling is not as ideal, please update _lastPos.txt_ file, use "u" command, then "r" command. (Further details please refer to "u" command above)

g - Gripper functions
- This command is used to test if gripper Bluetooth is connected properly.
- 'i' for closing the gripper.
- 'o' for opening the gripper.
- 'p' then number for rotating the gripper at input degree.
- 'b' for exiting "g" command, and back to the initialization menu.
- any other keys to stop the linear rail from current motion.

j - Read _model.json_ and update model parameters
- If _model.json_ is updated and saved, run this command to update the parameters saved in the program.

i - Info: show menu
- Use this command for showing the menu of the initialization section.

n - Move on to Next section
- Move on to the next section of the programme. Menu of the next section will appear.

### Operation mode
t - Read from _bricks.csv_ file and run brick placing trajectory
- Every brick position is defined per line in _bricks.csv_, for example as `7.3 6.2 -3.5070 -0.0344 0`. The first 3 numbers are the xyz position of the brick, where -3.507 is at ground level. The fourth number is the yaw (z-rotation) of the EE in radian. The last number is the brick rotation in degree, where positive x axis is 0°.
- If possible, simulate the yaw angle for all brick positions so as to improve the CDPR workspace and performance.
- A "dry run" without brick can be run to check if the brick pick-up position and brick placing height is desirable. Updates in __model.json_ can be made for `"brickPickUp"` and `"endEffOffset"` if needed. Please return to previous section with "r" command and update the model parameters with "j" command. (Please refer to details above.)
- __IMPORTANT!__ System emergency stop is implemented. Trajectory will pause upon any keyboard keys hit. A confirmation question will appear, so you can decide whether to resume or abort the trajectory.

m - Manual input using w,a,s,d,r,f
- 'w' and 's' for + and - in y-direction movement
- 'a' and 'd' for - and + in x-direction movement
- 'r' and 'f' for + and - in z-direction movement
- 'h' for homing with trajectory planning
- 'i' for closing the gripper
- 'o' for opening the gripper
- 'p' then a number for rotating the gripper at input degree
- 'x' for changing step size. Note that the unit is in meters. Default step size is 0.01m.
- 'q' for exiting manual input mode

p - Read from _traj.csv_ file for point-to-point trajectory
- Define the trajectory in the form of 6 DoF pose and time in ms a line (eg. `7.3, 6.2, -2.7, 0, 0, -0.0344, 350`).
- Save the file before running the "p" command.
- __IMPORTANT!__ System emergency stop is implemented. (Further details please refer to "t" command above)

e - Read from _extern.csv_ file for step-to-step trajectory
- Define the trajectory in the form of 6 DoF pose in a line (eg. `7.3, 6.2, -1.7, 0, 0, -0.0344`).
- Save the file before running the "e" command.
- Every line of the trajectory will be run at approximate the system frequency defined in global const `MILLIS_TO_NEXT_FRAME`. Default frequency is 1000/20 = 50 Hz.
- __IMPORTANT!__ System emergency stop is implemented. (Further details please refer to "t" command above)
- Please find more details at [Run External Trajectory Point Steps](https://github.com/lwylam/YES_teknicSys/wiki/Run-External-Trajectory-Point-Steps)

q - Request the current torque readings
- Use this command for reading the measured torque in percentage for each Teknic motor.

i - Info: show menu
- Use this command for showing the menu of the operation section.

r - Return to previous section
- Use this command for returning to the initialization section. Since the menu of the previous section will not show upon using this "r" command, one can use the "i" command to check whether the program has successfully returned to the initialization section.

n - Prepare to disable motors and exit program
- Move on to the next section of the program, which is to prepare for shut down.

### Correctly quitting the program
Upon coming to this point of the program, the current position will be saved in _lastPos.txt_. The EE gripper will return to 0° position.
If you are to cut off the power supply afterwards, please home the robot first, because the internal counts of the motors will be lost. Please also wait till the program reads `Teknic motors are disabled` before switching off the Bluetooth power supply so that the last position of gripper is saved.

If you have not safely come to this part of the program, then the program has probably crashed.....
But hope that you can find a way to recover the robot / system from the functions in the initialization section when you restart the program. Good luck ;)

_Last updated 02/11/2022_