In order to enable the interrupting feature to continuously update a new goal position for the Teknic motors in the CDPR, the firmware version [TEK32CS10_1.7.6_D301](https://github.com/lwylam/YES_teknicSys/blob/main/firmware/TEK32CS10_1.7.6_D301.rom) is used.

### Change the Motor Firmware to 1.7.6

Whenever using a new motor in the system, always use ClearView to check the motor's firmware version. If it is not 1.7.6, then use the firmware file above for the update. Steps are as follows.

1. Connect the new motor to the computer and selecet it in ClearView.
2. Make sure the communication is stable throughout the firmware update process. (__IMOPORTANT!__ If connection is unstable, ie. ClearView program may unexpectedly serach again for the motor network, then one should not update the motor firmware, risking to break the motor driver.)
3. Go to _File_ -> _Firmware Update..._
4. Choose the downloaded .rom file for 1.7.6
5. Follow closely to the instructions prompted. Wait patiently. The process should take a few minutes.
6. To double confirm the firmware has been updated correctly, in ClearView go to _About_ -> _About..._ The firmware of the motor should show 1.7.6.

### Troubleshooting

If any Teknic motors firmware is not installed as 1.7.6, when running/debugging the program, an error will occur at

`theNode.Info.Ex.Parameter(98, 1);           //enable interrupting move`

in `int CheckMotorNetwork()`. Thus, please follow the instructions above to change the firmware version accordingly.

_Last updated 12/10/2022_
