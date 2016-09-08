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
