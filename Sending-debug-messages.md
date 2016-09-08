```c++
gcs_send_text_fmt(MAV_SEVERITY_INFO, "my debug message string");
gcs_send_text(MAV_SEVERITY_WARNING, "my debug message string");
```

Debug messages can be read using QGroundControl in "Widgets->Info View".

The functions are defined in:
* ArduSub/GCS_Mavlink.cpp

## Remark
When printing parameters to the terminal, make sure to type cast variables. For instance variables defined as AP_Float must be type casted to **float** before printing. If not, it will just show 0.00.