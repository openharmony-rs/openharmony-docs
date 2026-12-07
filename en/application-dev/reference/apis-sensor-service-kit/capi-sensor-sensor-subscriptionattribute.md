# Sensor_SubscriptionAttribute
<!--Kit: Sensor Service Kit-->
<!--Subsystem: Sensors-->
<!--Owner: @dilligencer-->
<!--Designer: @butterls-->
<!--Tester: @zhaofangyuan-->
<!--Adviser: @hu-zhiqiong-->
<!-- md-trans-meta sourceCommit=cc1ac1a8be74b658ceeb5fd670db6be81ba34f15 translatedAt=2026-12-04T10:21:00.242Z pushedAt=2026-12-07T01:01:26.384Z nl=1 -->

```c
typedef struct Sensor_SubscriptionAttribute Sensor_SubscriptionAttribute
```

## Overview

Defines a struct for the sensor subscription attribute, including the sensor type, sampling rate, and data reporting interval. This attribute is applicable to sensor data subscription scenarios, helping developers configure the subscription mode based on service requirements and providing flexible capabilities for obtaining sensor data. This attribute can be used for step count and heart rate data subscription in health and fitness apps, real-time collection of temperature and humidity data in environment monitoring apps, and status change monitoring in device control apps.

**Since**: 11

**Related module**: [Sensor](capi-sensor.md)

**Header file**: [oh_sensor_type.h](capi-oh-sensor-type-h.md)

