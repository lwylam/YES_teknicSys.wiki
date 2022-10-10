### model.json Example
A typical _model.json_ follows the structure below:

```
{
    "ModelName": "YES",
    "tekMotorNum": 8,    
    "railNum": 4,
    "home": [7.3, 6.2, -2.7, 0, 0, -0.0344],
    "limit": [-0.1, 11.5, -0.02, 13.8, -3.75, 0.3],
    "brickPickUp": [9.916, 6.729, -2.92629, 0, 0, 0.0148],
    "endEffOffset": -0.042,
    "targetTorque": -4.7,
    "absTorqueLmt": 85.0,
    "toMotorCmdScale": 509295.8179,
    "railCmdScale": 3840000,
    "pulleyRadius": 0.045,
    "pulleyZdir": [-1, -1, -1, -1, 1, 1, 1, 1],
    "frameAttachments":[
        [-0.1135, 0.2817, -3.3036],
        [11.4863, -0.0735, -3.4273],
        [10.7502, 11.2127, -3.3964],
        [1.5466, 13.8973, -3.3883],
        [-0.0190, -0.0288, 0.0544],
        [11.7885, -0.0267, 0.0261],
        [10.6545, 11.5086, 0.0415],
        [1.2375, 13.8490, 0.0592]
    ],
    "endEffectorAttachments":[
        [-0.180, -0.220, 0.100],
        [0.180, -0.220, 0.100],
        [0.180, 0.220, 0.100],
        [-0.180, 0.220, 0.100],
        [-0.180, -0.220, -0.100],
        [0.180, -0.220, -0.100],
        [0.180, 0.220, -0.100],
        [-0.180, 0.220, -0.100]
    ]
}
```

### Element Explanation
`"ModelName"` is a name given for easy identification. This does not affect the actual operation of the cable robot, so please feel free to name it to your convenience.

`"tekMotorNum"` is usually the number of Teknic motors that are connected in the cable robot. However, if it is desired that a lesser number of motors is used in the system, ie. for a 3-cable suspended robot instead of all 8 motors, then please define the number as 3, and the programme will only command the first 3 motors to move for the rest of the robot operation.

`"railNum"` is usually the number of TwinCat linear rail motors that are connected in the system. However, if it is desired that a lesser number of motors is used in the system, ie. for a 2-rail robot instead of all 4 motors, then please define the number as 2, and the programme will only command the first 2 motors to move for the rest of the robot operation.

`"home"` is the robot position that is used for homing. Usually a pose closer to the center of the workspace would be ideal, where the overall cable tensions are similar. The 6 array elements are x, y, z positions in meter, x, y, z rotations in radian respectively.

![Home Position](https://github.com/lwylam/GUI_CDPR_Control/blob/main/images/EE_coordinates.jpeg)

`"limit"` is a roughly defined boundary to prevent out-of-workspace motions in manual mode. The 6 array elements are x lower and upper bound, y lower and upper bound, and z lower and upper bound.

`"brickPickUp"` is the 6 DoF robot position that is used for picking up bricks from the 5th pole. Yaw angle can be included to improve workspace and performance at the intented location.

`"endEffOffset"` is the z-direction offset added to the EE so that it places a brick at ground level when input z-value is -3.507. Note that -ve is to move the EE further down.

`"targetTorque"` is a percentage of full torque of the motor, used for tightening the cables in the initialization section. Note that -ve is the direction for retrieving cables.

`"toMotorCmdScale"` is the scaling for cable length in meters to motor internal count. For example, 6400 encoder count per revolution, 25 times gearbox, 50mm spool radius gives 6400\*25/(2\*pi\*0.05), which is 509295.8179 . If needed, empirical results can be used in this scaling.

`"railCmdScale"` is the scaling for linear rail distance in meters to motor internal count. Calculations similar to `"toMotorCmdScale"` can be done. If needed, empirical results can be used in this scaling.

`"pulleyRadius"` is the radius in meter of the pulley from the center to where the cable runs. This is the pulley from which the cable comes out of the frame to the end effector.

Assuming the pulleys run in the z direction, `"pulleyZdir"` indicates the side of pulley that the cables pass through. 1 is for cable going over the pulley, -1 is for going under pulley.

`"frameAttachments"` is the list of xyz coordinates where the cables come out from the frame to the end effector. This point is on the pulley, marked as follows.

![Frame Attachment Point on Pulley](https://github.com/lwylam/GUI_CDPR_Control/blob/main/images/pulleyFrmOut.png)

![Frame Coordinates](https://github.com/lwylam/GUI_CDPR_Control/blob/main/images/Frame_coordinates.jpeg)

`"endEffectorAttachments"` is the list of xyz coordinates from the defined end effector origin to its cable attachment points.

![Frame Attachment Point on Pulley](https://github.com/lwylam/GUI_CDPR_Control/blob/main/images/EE__attachment_coordinates.jpeg)

**IMPORTANT!** The sequence as listed in `"pulleyZdir"`, `"frameAttachments"` and `"endEffectorAttachments"` must match with the motor sequence plugged on the SC-Hub. Please pay extra attention to the `"frameAttachments"` sequence if crossed cable configuration is adapted.

_Last updated 10/10/2022_