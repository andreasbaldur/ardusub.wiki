## Introduction
This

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

## Attitude Rate Controllers

## Setting Reference / Target

