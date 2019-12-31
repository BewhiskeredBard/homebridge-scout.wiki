See https://github.com/KhaosT/HAP-NodeJS/blob/master/src/lib/gen/HomeKit.ts.

# HomeKit Mapping

|Scout Device Type|HomeKit Accessory Category|HomeKit Services|
|-|-|-|
|hub†|`SECURITY_SYSTEM`|`SecuritySystem`, `BatteryService`, `TemperatureSensor`, `Switch`‡|
|`access_sensor`|`SENSOR`|`ContactSensor`, `TemperatureSensor`|
|`door_panel`|`SENSOR`|`ContactSensor`, `TemperatureSensor`, `HumiditySensor`|
|`smoke_alarm`|`SENSOR`|`SmokeSensor`|
|`motion_sensor`|`SENSOR`|`MotionSensor`|
|`water_sensor`|`SENSOR`|`LeakSensor`‡|
|`glass_break`|`SENSOR`|`ContactSensor`‡|

† Scout hubs are not represented as "devices" by the Scout API. Their state can be fetched via *Get Modes* and set via *Set Modes*.<br>
‡ Not yet supported.