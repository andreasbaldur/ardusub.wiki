The RC-override commands send via the ROS package mavros, are perceived as radio signals in the ArduSub framework.  The Sub::rc_loop() is scheduled at 100 Hz which calls the read_radio() function.

## Deadzone
```c++
void Sub::default_dead_zones()
{
    channel_roll->set_default_dead_zone(30);
    channel_pitch->set_default_dead_zone(30);
    channel_throttle->set_default_dead_zone(30);
    channel_yaw->set_default_dead_zone(40);
    channel_forward->set_default_dead_zone(30);
    channel_lateral->set_default_dead_zone(30);
}
```
The _radio_trim variable is equal to 1500.

## CH_Channel
Two types of RC-Channels can be configured.
* RC_CHANNEL_TYPE_RANGE
* RC_CHANNEL_TYPE_ANGLE / RC_CHANNEL_TYPE_ANGLE_RAW
when an RC-override command (with value 1100 to 1900) is sent to a channel, this value is being translated into a control input (_control_in) using the `RC_Channel::set_pwm(int16_t pwm)` function. The _control_in is what is being used by the controllers. Note that the dead_zone is now used.

For example: For the channel_yaw, an RC-override command of:
* _radio_in = 1100 => _control_in = -4500
* 1460 < _radio_in < 1540 => _control_in = 0
* _radio_in = 1900 => 4500

## Computing desired yaw rate from _control_in:
```c++
// control_althold.cpp
float target_yaw_rate = get_pilot_desired_yaw_rate(channel_yaw->get_control_in());
// Attitude.cpp
float Sub::get_pilot_desired_yaw_rate(int16_t stick_angle)
{
    // convert pilot input to the desired yaw rate
    return stick_angle * g.acro_yaw_p;
}
```

The parameter g.acro_yaw_p = 4.5 (has been verified by test).

## Yaw acceleration limit
In **control_althold.cpp** after the target_yaw_rate has been computed, it is used by the `attitude_control.input_euler_angle_roll_pitch_euler_rate_yaw_smooth` which will check if a yaw acceleration limit is applied `if (get_accel_yaw_max_radss() > 0.0f) {..}`. It has been verified in practice that `get_accel_yaw_max_radss()` indeed does return 0. This means that the yaw rate target is sent directly to the yaw rate PI controller.