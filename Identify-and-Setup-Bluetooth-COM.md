## Connect End-Effector Gripper for the First Time
The main computer communicates with the gripper on the end-effector through Bluetooth. A HC-05 Bluetooth Module is used. Further details on the bluetooth-arduino connection can be found in [Getting Started with HC-05 Bluetooth Module & Arduino](https://create.arduino.cc/projecthub/electropeak/getting-started-with-hc-05-bluetooth-module-arduino-e0ca81). The following setup steps needed to be done once only for a new computer.


### Identify COM Port
1. Power up the gripper with the power supply. Please double check if the display panel on the EE is on too.
2. Turn on the Bluetooth on the computer.
3. Go to _Bluetooth & other devices_ -> _More Bluetooth options_ -> _COM Ports_ -> _Add..._
4. Select _Outgoing (your PC initiates the connection)_
5. If successful, a device named _H-C-2001-06-01 'Dev B'_ should be found. This is the bluetooth module of the gripper.
6. Return to _COM Ports_ and note which port is assigned to the bluetooth communication.

Further details can be found in the section _Controlling Arduino Using a Laptop or PC via Bluetooth Communication_ in [Arduino and HC-05 Bluetooth Module Complete Tutorial](https://howtomechatronics.com/tutorials/arduino/arduino-and-hc-05-bluetooth-module-tutorial/)

### Setup COM Port in the Program
1. In _teknicsys.cpp_, inside `main()`, look for the following section.
```
// Local varia)bles for COM port communication
HANDLE hComm, nanoComm; // Handle to the Serial port, https://github.com/xanthium-enterprises/Serial-Programming-Win32API-C
char ComPortName[] = "\\\\.\\COM9"; // Name of the arduino Serial port(May Change) to be opened,
char NanoComPortName[] = "\\\\.\\COM23"; // Name of the arduino Serial port(May Change) to be opened,
```
2. Change the `ComPortName[]` to the corresponding port number, and compile the program before running the _teknicsys.exe_.
3. Run _teknicsys.exe_ and a window should prompt for the pin of the bluetooth module. The password is '1234'.

## Troubleshooting
Occasionally the bluetooth connection is lost, especially after restarting the program but not the gripper power. In this situation, simply open the case of the EE and press the reset button on the Arduino board.

If it is observed that
* rotation command sent without gripper rotatiing
* open/close gripper command sent, yet respond message shows reading value of 0.0
* power supply is on but gripper rotation is not locked

Please reset the Arduino as described above.

_Last updated 10/10/2022_