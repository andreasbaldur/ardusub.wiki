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

The control parameters are defined in _ArduSub/config.h_ as:

```c++
#define ALT_HOLD_P            1.0f

// Velocity (vertical) control gains
#define VEL_Z_P       5.0f

// Accel (vertical) control gains
#define ACCEL_Z_P     0.50f
#define ACCEL_Z_I     1.00f
#define ACCEL_Z_D     0.0f
#define ACCEL_Z_IMAX  800
#define ACCEL_Z_FILT_HZ   20.0f

// default maximum vertical velocity and acceleration the pilot may request
#define PILOT_VELZ_MAX    50     // maximum vertical velocity in cm/s
#define PILOT_ACCEL_Z_DEFAULT 50 // vertical acceleration in cm/s/s while altitude is under pilot control

// max distance in cm above or below current location that will be used for the alt target when transitioning to alt-hold mode
#define ALT_HOLD_INIT_MAX_OVERSHOOT 200
// the acceleration used to define the distance-velocity curve
#define ALT_HOLD_ACCEL_MAX 250    // if you change this you must also update the duplicate declaration in AC_WPNav.h
```

Be aware when investigating the controller parameters. One can easily be fooled! At first, it seems like parameters are defined in _config.h_, but when the actual PID parameters are printed to the terminal, some quite different values will show up:
```c++
    gcs_send_text_fmt(MAV_SEVERITY_INFO, "g.pid_accel_z.kP() = %f",(float)(g.pid_accel_z.kP()));    // 1.0
    gcs_send_text_fmt(MAV_SEVERITY_INFO, "g.pid_accel_z.kI() = %f",(float)(g.pid_accel_z.kI()));    // 3.0
    gcs_send_text_fmt(MAV_SEVERITY_INFO, "g.pid_accel_z.kD() = %f",(float)(g.pid_accel_z.kD()));    // 0.0
    gcs_send_text(MAV_SEVERITY_INFO,"---");
    gcs_send_text_fmt(MAV_SEVERITY_INFO, "g.p_alt_hold.kP() = %f",(float)(g.p_alt_hold.kP()));      // 3.0
    gcs_send_text(MAV_SEVERITY_INFO,"---");
    gcs_send_text_fmt(MAV_SEVERITY_INFO, "g.p_vel_z.kP() = %f",(float)(g.p_vel_z.kP()));            // 8.0
```
