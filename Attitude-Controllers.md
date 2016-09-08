## Introduction
...

## Main loop
The loop which runs the attitude (and depth) controllers are the `void Sub::fast_loop()` which is scheduled at a rate of 400 Hz. The most important functions of this task is:

```c++
// Main loop - 400hz
void Sub::fast_loop()
{

    // IMU DCM Algorithm
    read_AHRS();

    // both roll/pitch yaw stabilization
    attitude_control.rate_controller_run();

    // send outputs to the motors library
    motors_output();

    // run the attitude controllers
    update_flight_mode();
}
```

The roll and pitch are stabilized to 0, whereas the user can specify a yaw-rate target. The function `attitude_control.rate_controller_run()` runs the low-level reference-filtered PI(D) controllers taking an angular velocity target. The output of the controllers are the normalized (in range [-1;+1]) motor control signals, which will be handled by `motors_output()` that uses the 6-DOF BlueROV configuration as a mixer for computing the amount of thrust demanded on each of the 6 thrusters. The `update_flight_mode()` switches on the selected flight mode. For instance, while being in the **ALT_HOLD** flight-mode means running the `void Sub::althold_run()` (found in _Ardusub/control_althold.cpp_). This function deals with specifying targets to the rate controllers.

## Setting Reference / Target (Sub::althold_run())

## Attitude Rate Controllers



