## Introduction

## Mapping RC-Input to Target Climb Rate
As seen in _ArduSub/radio.cpp_ the *channel_throttle* is configured as:

```c++
channel_throttle = RC_Channel::rc_channel(2);
channel_throttle->set_default_dead_zone(30);
channel_throttle->set_range(0, THR_MAX);  // where THR_MAX is 1000
```

It has been verified that channel_throttle->get_control_in() behaves as follows:
RC-Override = 1100 => 0
RC-Override = 1130 => 0 (exactly at deadzone)
RC-Override = 1900 => 1000
in other words a linear scale from 30 to 1000.

## Position Controller Parameters
The `AC_PosControl pos_control` object is declared in _ArduSub/Sub.h_ and the object is constructed in _ArduSub/Sub.cpp_:

```c++
pos_control(ahrs, inertial_nav, motors, attitude_control,
                g.p_alt_hold, g.p_vel_z, g.pid_accel_z,
                g.p_pos_xy, g.pi_vel_xy),
```

At first, it seems like the control parameters are defined in _ArduSub/config.h_:

```c++
#define ALT_HOLD_P            1.0f
#define VEL_Z_P       5.0f
#define ACCEL_Z_P     0.50f
#define ACCEL_Z_I     1.00f
#define ACCEL_Z_D     0.0f
```
But be aware that this is not true as long as the parameters are saved in the Pixhawk memory! When the actual PID parameters are printed to the terminal, some quite different values will show up:
```c++
    gcs_send_text_fmt(MAV_SEVERITY_INFO, "g.pid_accel_z.kP() = %f",(float)(g.pid_accel_z.kP()));    // 1.0
    gcs_send_text_fmt(MAV_SEVERITY_INFO, "g.pid_accel_z.kI() = %f",(float)(g.pid_accel_z.kI()));    // 3.0
    gcs_send_text_fmt(MAV_SEVERITY_INFO, "g.pid_accel_z.kD() = %f",(float)(g.pid_accel_z.kD()));    // 0.0
    gcs_send_text_fmt(MAV_SEVERITY_INFO, "g.p_alt_hold.kP() = %f",(float)(g.p_alt_hold.kP()));      // 3.0
    gcs_send_text_fmt(MAV_SEVERITY_INFO, "g.p_vel_z.kP() = %f",(float)(g.p_vel_z.kP()));            // 8.0
```
The parameters can also be read through ROS using:
```bash
rosrun mavros mavparam get POS_Z_P
rosrun mavros mavparam get VEL_Z_P
rosrun mavros mavparam get ACCEL_Z_P
rosrun mavros mavparam get ACCEL_Z_D
rosrun mavros mavparam get POS_Z_P
```
These values will overwrite the ones defined in _config.h_

## Internal variables
```
  _throttle_hover:    0.5
  _speed_down_cms: -150.0
    _speed_up_cms:  250.0
       _speed_cms:  500.0
     _accel_z_cms:  250.0
_accel_last_z_cms:    0.0
       _accel_cms:  100.0
      _jerk_cmsss: 1700.0
```

## Altitude Control Loop

```c++
void Sub::althold_run()
{
    // get pilot desired climb rate
    float target_climb_rate = get_pilot_desired_climb_rate(channel_throttle->get_control_in());
    target_climb_rate = constrain_float(target_climb_rate, -g.pilot_velocity_z_max, g.pilot_velocity_z_max);

    // compute and set target-depth level based on user input
    pos_control.set_alt_target_from_climb_rate_ff(target_climb_rate, G_Dt, false);

    // run the z-position control loop
    pos_control.update_z_controller();
}
```