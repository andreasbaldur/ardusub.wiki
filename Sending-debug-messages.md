```c++
gcs_send_text_fmt(MAV_SEVERITY_INFO, "my debug message string");
gcs_send_text(MAV_SEVERITY_WARNING, "my debug message string");
```

Debug messages can be read using QGroundControl in "Widgets->Info View".

The functions are defined in:
* ArduSub/GCS_Mavlink.cpp