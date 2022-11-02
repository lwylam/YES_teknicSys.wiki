This serves as a futher explanation page for the 'e' command in [Operation mode](https://github.com/lwylam/YES_teknicSys/wiki/Main-Program-User-Guide#operation-mode).

### Objective and File Definition
The objective of this 'e' command is to run the pre-defined task-space poses listed in _extern.csv_ at the trajectory frequency defined in the global const `MILLIS_TO_NEXT_FRAME` in _teknicsys.cpp_. By doing so, more complicated trajectories can be achieved with non-uniform curves and time-varying accelerations.

The _extern.csv_ file is defined with one pose step at a line. The first three elements are the xyz positions in meters, and the next three elements are the xyz rotations in radian. An example excerpt is as follows:

```
3.415059, 10.011030, -1.287019, 0.000000, 0.000000, -0.062500
3.401529, 10.027515, -1.278954, 0.000000, 0.000000, -0.062500
3.387969, 10.043965, -1.270866, 0.000000, 0.000000, -0.062500
3.374380, 10.060381, -1.262756, 0.000000, 0.000000, -0.062500
3.360764, 10.076765, -1.254627, 0.000000, 0.000000, -0.062500
3.347123, 10.093119, -1.246478, 0.000000, 0.000000, -0.062500
3.333457, 10.109445, -1.238313, 0.000000, 0.000000, -0.062500
3.319770, 10.125744, -1.230131, 0.000000, 0.000000, -0.062500
3.306061, 10.142018, -1.221935, 0.000000, 0.000000, -0.062500
```

Please always make sure the file is saved **before** running the 'e' command in the terminal.

### Immediate Torque Measured Recording Function
There is a function written specifically for this 'e' command to record the torque measured in the 8 Teknic motors as the trajectory defined is running. The function is defined as `RecordMotorTrq(CDPR &r)` in _teknicsys.cpp_. This function is called in every step of the extern trajectory, and writes the measured torques (in terms of percentage of maximum torque of motor) into the _extern_log.csv_ file. Each line consists of the 8 measured motor torque, 6 pose data of the CDPR, and the time elapsed in ms from when this function is last called (ie. time from last step) at every step.

**NOTE** that since the time from the last call of function may varies at the beginning of the 'e' command, the time recorded in the first step in _extern_log.csv_ can be neglected.

Here is an example excerpt of a typical _extern_log.csv_:

```
-0.700407, -0.93998, -1.0941, -0.595117, -0.67294, -0.297528, -1.13988, -0.0122075, 7.3, 6.2, -2.7, 0, 0, -0.0344, 60323
-0.564598, -1.11394, -1.03001, -0.607325, -0.685148, -0.131218, -1.16887, -0.190743, 7.3, 6.20009, -2.7, 0, 0, -0.0344, 30
0.273143, 0.31587, -1.95931, -1.01017, 0.21058, 0.306683, -1.48627, -1.51373, 7.3, 6.20036, -2.7, 0, 0, -0.0344, 33
0.543235, 0.354018, -1.4237, -1.11699, -0.0076297, 0.401282, -1.41607, -1.51221, 7.3, 6.20081, -2.7, 0, 0, -0.0344, 34
0.302136, 0.450153, -1.36267, -1.48016, 0.0488301, 0.337199, -1.78993, -1.19634, 7.3, 6.20144, -2.7, 0, 0, -0.0344, 34
0.257884, 0.271617, -1.52289, -1.29247, 0.0686673, 0.241074, -1.45575, -1.29247, 7.3, 6.20225, -2.7, 0, 0, -0.0344, 33
0.816378, 0.482197, -1.15972, -1.31841, 0.077823, 0.234971, -1.89369, -1.18566, 7.3, 6.20324, -2.7, 0, 0, -0.0344, 33
0.483723, 0.659207, -1.67396, -1.26653, 0.532553, 0.393653, -1.32909, -1.70142, 7.3, 6.20441, -2.7, 0, 0, -0.0344, 33
0.103764, 1.06205, -1.5061, -1.07884, 0.656155, 0.344828, -1.28637, -1.61902, 7.3, 6.20576, -2.7, 0, 0, -0.0344, 34
```

### Empirical Operation Frequency
Upon multiple trials of running the 'e' command, it is observed that the `RecordMotorTrq(CDPR &r)` functions takes about 15ms. Adding to the around 20ms needed for sending position commands to the Teknic motors at every step, the actual trajectory update frequency ranges from 33ms to 42ms. Thus, it would be more optimal to generate an _extern.csv_ trajectory at the frequency of 1000/40ms = 25Hz. Tests have been made at such frequencies and the CDPR performance is visually satisfying.

_Last updated 02/11/2022_