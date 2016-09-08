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