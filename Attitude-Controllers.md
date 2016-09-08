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

## Setting Reference / Target
As mentioned above, the set-points are set in the `Sub::althold_run()`. Assuming the Pixhawk is armed, and in the **ALT_HOLD** flight mode, the basic functionality as seen from the attitude controllers (leaving out altitude control and direct surge/sway thrust commands) can be summarized as:

```c++
void Sub::althold_run()
{
    ...
    // get pilot's desired yaw rate
    float target_yaw_rate = get_pilot_desired_yaw_rate(channel_yaw->get_control_in());
    
    // call attitude controller
    attitude_control.input_euler_angle_roll_pitch_euler_rate_yaw_smooth(target_roll, target_pitch, target_yaw_rate, get_smoothing_gain());
    ...
}
```
In other words, the desired yaw rate target (psi_dot is the yaw Euler angle derivative) is read. This is sent to the attitude controller along with roll and pitch target angles. The smoothing gain only applies to the roll/pitch control system.

## Attitude Controllers
Here the functionality of `attitude_control.input_euler_angle_roll_pitch_euler_rate_yaw_smooth(...)` will be discussed. Looking into the code, it becomes clear that a lot of things are going on. The following code explanation provides the absolute minimum and is explained with an eye to the yaw-rate control.

```c++
void AC_AttitudeControl::input_euler_angle_roll_pitch_euler_rate_yaw_smooth(float euler_roll_angle_cd, float euler_pitch_angle_cd, float euler_yaw_rate_cds, float smoothing_gain)
{
    // Convert from centidegrees on public interface to radians
    float euler_yaw_rate_rads = radians(euler_yaw_rate_cds*0.01f); // psi_dot_des

    // Save the desired Euler yaw rate (:= psi_dot_des(k) = r_des(k))
    _att_target_euler_rate_rads.z = euler_yaw_rate_rads;

    // Compute desired yaw angle at next time step using Euler integration of desired yaw rate
    // psi_des(k+1) = psi_des(k) + psi_dot_des(k) * dt
    // Result is saved in: _att_target_euler_rad.z
    // The output rate is used to update the attitude target Euler angles and is fed forward into the rate controller.
    update_att_target_yaw(_att_target_euler_rate_rads.z, AC_ATTITUDE_RATE_STAB_YAW_OVERSHOOT_ANGLE_MAX_RAD);

    // Convert euler angle derivative of desired attitude into a body-frame angular velocity vector for feedforward
    // Inputs: [phi_dot,theta_dot,psi_dot]_des(k) := _att_target_euler_rate_rads
    //         [phi,theta,psi]_des(k+1) := _att_target_euler_rad
    // Output: [p,q,r]_des(k) := _att_target_ang_vel_rads
    // Note: if roll and pitch are stabilized to 0, then this function simply applies the identity matrix to the attitude target euler rates leaving them unchanged.
    euler_rate_to_ang_vel(_att_target_euler_rad, _att_target_euler_rate_rads, _att_target_ang_vel_rads);

    // Call attitude controller, where:
    // _att_target_euler_rad := desired attitude at next time step (k+1)
    // _att_target_ang_vel_rads := desired angular velocity at current time step (k)
    attitude_controller_run_euler(_att_target_euler_rad, _att_target_ang_vel_rads);
```

```c++
void AC_AttitudeControl::update_att_target_yaw(float euler_yaw_rate_rads, float overshoot_max_rad)
{
    // Compute constrained angle error
    float angle_error = constrain_float(wrap_PI(_att_target_euler_rad.z - _ahrs.yaw), -overshoot_max_rad, overshoot_max_rad);

    // Update attitude target from constrained angle error
    // Denne udregner den nuværende ønskede yaw-vinkel.
    _att_target_euler_rad.z = angle_error + _ahrs.yaw;

    // Increment the attitude target
    // Givet at der er et ønske om at ændre hastighed, så beregnes her den nye ønskede orientering
    _att_target_euler_rad.z += euler_yaw_rate_rads * _dt;   // psi_des(k+1) := psi_des(k) + r_des(k) * dt, dvs. den ønskede vinkel til næste tidsskridt

    // I og med at vi arbejder med en vinkel, så sikres at den stadig ligger i 2pi området.
    _att_target_euler_rad.z = wrap_2PI(_att_target_euler_rad.z);
}
```

## Attitude Rate Controllers



