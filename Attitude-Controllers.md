Main control loop rate (config.h)
```c++
# define MAIN_LOOP_RATE    400
# define MAIN_LOOP_SECONDS 0.0025f
```

The attitude controllers are defined in: ardusub/libraries/AC_AttitudeControl/AC_AttitudeControl_Multi.h
```c++
// Roll/pitch rate controllers
#define AC_ATC_MULTI_RATE_RP_P           0.135f
#define AC_ATC_MULTI_RATE_RP_I           0.090f
#define AC_ATC_MULTI_RATE_RP_D           0.0036f
#define AC_ATC_MULTI_RATE_RP_IMAX         0.444f
#define AC_ATC_MULTI_RATE_RP_FILT_HZ      20.0f
// Yaw rate controllers
#define AC_ATC_MULTI_RATE_YAW_P           0.180f
#define AC_ATC_MULTI_RATE_YAW_I           0.018f
#define AC_ATC_MULTI_RATE_YAW_D           0.0f
#define AC_ATC_MULTI_RATE_YAW_IMAX        0.222f
# define AC_ATC_MULTI_RATE_YAW_FILT_HZ     30.0f
```