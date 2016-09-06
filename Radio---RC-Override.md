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
´´´