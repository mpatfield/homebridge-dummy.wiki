You can attach these sensors to any accessory. This can be useful for triggering HomeKit notifications in the Home app. Some sensor types, like `LeakSensor`, will ignore _Do Not Disturb_ on your phone, so you are always notified.

In JSON, this is achieved via the `sensor` object.

Valid values for `sensor.type` are:
- `CarbonDioxideSensor`
- `CarbonMonoxideSensor`
- `ContactSensor`
- `LeakSensor`
- `MotionSensor`
- `OccupancySensor`
- `SmokeSensor`

Setting `sensor.timerControlled` to `true` will cause the sensor to be activated if the accessory is reset automatically, but not if it is reset manually. This is useful when you want to get an alert only when a device has not been interacted with for a period of time. For example, getting an alert when the fridge has been left open, but not if it is closed before the `Auto-Reset` timer fires.