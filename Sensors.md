Sensors can be useful for triggering HomeKit notifications in the Home app. Some sensor types, like `LeakSensor`, will ignore _Do Not Disturb_ on your phone, so you are always notified.

Valid sensor types are:
- `CarbonDioxideSensor`
- `CarbonMonoxideSensor`
- `ContactSensor`
- `LeakSensor`
- `MotionSensor`
- `OccupancySensor`
- `SmokeSensor`

### Top-Level Accessories

If you select a sensor as the primary accessory type, then the only way to change its value is via [Schedule](https://github.com/mpatfield/homebridge-dummy/wiki/Schedule) or [Webhooks](https://github.com/mpatfield/homebridge-dummy/wiki/Webhooks). This can be useful for mirroring the state of some real-world device that can push its state to Homebridge Dummy.

### Attached Sensors

Alternatively, you can attach these sensors to any accessory. For instance, adding a sensor to a `Switch` allows you to trigger it either manually or via HomeKit automations.

In JSON, this is achieved via the `sensor` object.

You can change the sensor's behavior using `sensor.behavior`. There are two available behaviors:
- `MIRROR` — sensor state will mirror the accessory, so if the accessory is on, then the sensor will be in an active state and vice versa. This is the default behavior.
- `TIMER` - causes the sensor to be activated if the accessory is reset automatically, but not if it is reset manually

`TIMER` is useful when you want to get an alert only when a device has not been interacted with for a period of time. For example, getting an alert when the fridge has been left open, but not if it is closed before the `Auto-Reset` timer fires.