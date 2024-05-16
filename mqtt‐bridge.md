`mqtt-bridge`, as the name suggests, acts as a bridge between MQTT and ROS topics. It allows communication through JSON-encoded MQTT messages, which are then translated into ROS messages (and vice versa). This page serves as a brief overview of the currently implemented topics.

In all the JSON definitions, `Timestamp` unit is Unix Time Milliseconds.

# MQTT -> ROS
## Wheels

MQTT topic name: `RappTORS/Wheels`

JSON fields:
| type | name |
| --- | --- |
|unsigned int| `commandId` |
|double| `frontLeft` |
|double| `frontRight` |
|double| `rearLeft` |
|double| `rearRight` |
|unsigned int64| `Timestamp` |

Example JSON message: `{"commandId": 2, "frontLeft": 2.0, "frontRight": 3.0, "rearLeft": 4.0, "rearRight": 5.0, "Timestamp":1690702283284}`

ROS topic name: `/CAN/TX/set_motor_vel`

ROS message definition:
```
Header header
uint8 commandId
float32 frontLeft
float32 frontRight
float32 rearLeft
float32 rearRight
```

# ROS -> MQTT
## Vesc Status

ROS topic name: `/CAN/RX/vesc_status`

ROS message definition:
```
Header header
int32 VescId
int32 ERPM
float32 Current
float32 DutyCycle
float32 AhUsed
float32 AhCharged
float32 WhUsed
float32 WhCharged
float32 TempFet
float32 TempMotor
float32 CurrentIn
float32 PidPos
float32 Tachometer
float32 VoltsIn
float32 ADC1
float32 ADC2
float32 ADC3
float32 PPM
```

MQTT topic name: `RappTORS/VescStatus`

JSON fields:
| type | name |
| --- | --- |
|int| `VescId` |
|int| `ERPM` |
|double| `Current` |
|double| `DutyCycle` |
|double| `AhUsed` |
|double| `AhCharged` |
|double| `WhUsed` |
|double| `WhCharged` |
|double| `TempFet` |
|double| `TempMotor` |
|double| `CurrentIn` |
|double| `PidPos` |
|double| `Tachometer` |
|double| `VoltsIn` |
|double| `ADC1` |
|double| `ADC2` |
|double| `ADC3` |
|double| `PPM` |
|unsigned int64| `Timestamp` |

Example JSON message: `{"ERPM":456,"VescId":123,"ADC1":12.199999809265137,"ADC2":13.300000190734864,"ADC3":14.399999618530274,"AhCharged":3.299999952316284,"AhUsed":2.200000047683716,"Current":6.28000020980835,"CurrentIn":8.800000190734864,"DutyCycle":1.100000023841858,"PPM":15.5,"PidPos":9.899999618530274,"Tachometer":10.0,"TempFet":6.599999904632568,"TempMotor":7.699999809265137,"VoltsIn":11.100000381469727,"WhCharged":5.5,"WhUsed":4.400000095367432,"Timestamp":1715879299971}`

## Zed IMU Data
ROS topic name: `/zed2/zed_node/imu/data`

ROS message definition: in `sensor_msgs/Imu`

MQTT topic name: `RappTORS/ZedImuData`

JSON fields:
| type | name |
| --- | --- |
|double[9]| `orientation_covariance` |
|double[9]| `angular_velocity_covariance` |
|double[9]| `linear_acceleration_covariance` |
|JSON object containing `x`, `y`, `z` doubles| `angular_velocity` |
|JSON object containing `x`, `y`, `z` doubles| `linear_acceleration` |
|JSON object containing `x`, `y`, `z`, `w` doubles| `orientation` |
|unsigned int64| `Timestamp` |

Example JSON message: `{"orientation_covariance":[4.8955332821634458e-11,-3.6965128772692148e-13,-3.3843400421061214e-12,-3.6965128772692148e-13,5.031457332660441e-11,-1.052297220315897e-12,-3.384339230442221e-12,-1.052296611567972e-12,4.547803047804583e-11],"angular_velocity_covariance":[1.5710681081010362e-9,0.0,0.0,0.0,3.745342011938313e-8,0.0,0.0,-0.0,3.734020890958771e-9],"linear_acceleration_covariance":[0.03295786306262016,0.0,0.0,0.0,0.07804334163665772,0.0,0.0,-0.0,0.02218848094344139],"angular_velocity":{"x":4.0,"y":5.0,"z":6.0},"linear_acceleration":{"x":7.0,"y":8.0,"z":9.0},"orientation":{"x":-3.0,"y":-2.0,"z":-1.0,"w":1.0},"Timestamp":1715879191536}`
