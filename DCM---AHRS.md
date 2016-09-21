ArduSub.cpp:
```c++
// Main loop - 400hz
void Sub::fast_loop()
{

    // IMU DCM Algorithm
    // --------------------
    read_AHRS();
}

void Sub::read_AHRS(void)
{
    // Perform IMU calculations and get attitude info
    //-----------------------------------------------
    ahrs.update();
}
```

Sub.h
```c++
#include <AP_AHRS/AP_AHRS.h>

// Inertial Navigation EKF
NavEKF EKF{&ahrs, barometer, rangefinder};
NavEKF2 EKF2{&ahrs, barometer, rangefinder};
AP_AHRS_NavEKF ahrs{ins, barometer, gps, rangefinder, EKF, EKF2, AP_AHRS_NavEKF::FLAG_ALWAYS_USE_EKF};
```

Looking at the "libraries/AP_AHRS" folder, there seems to be two ways of doing AHRS. One is using DCM and one is using NavEKF. See the "AHRS_Test.cpp" for an example.
