Welcome to the YES_teknicSys wiki!

Please find a list of contents on the right.

### Overview
This C++ program is written for the 8-motor cable robot with 4 vertical linear rails. This robot is developed for building a ~2.5m red-brick structure, aca the YES Pavilion.

### End Effector
The robot end-effector composes of a 360° rotating gripper. Two Dynamixel motors, an Arduino board and a Bluetooth module is housed in the end-effector. The communication between the gripper and the main computer running this C++ program is done via Bluetooth, please find the set up procedure in [Identify and Setup Bluetooth COM](https://github.com/lwylam/YES_teknicSys/wiki/Identify-and-Setup-Bluetooth-COM). 

The battery for the end-effector should be removed and charged after one day of operation (the battery can barely run for a day). Please also cover up the end-effector afterwards to prevent occasional rain or shower over the night damaging the electronics inside the case.

### Cable Robot System
The C++ program is very similar to the one used in the Science Museum. 8 Teknic motors are used for cable length control, and 4 Delta motors are used for the linear rails, which raise the bottom pulleys as the brick structure is being built. Pulleys are raise to avoid cable interference with the brick structure.

### Linear Rail System
Unlike the ones used in Science Museum, where all 12 motors are Teknic motors, the YES cable robot uses a mixture of Teknic and Delta motors. Twincat is used for communicating with the Delta motors, and the C++ program commands these motors via Twincat ADS. Thus, the Twincat program must be logged in and started before running the C++ main program. Note that errors are not detected in the main program, please pay attention if errors appear in the Twincat program.

_Last updated 19/10/2022_