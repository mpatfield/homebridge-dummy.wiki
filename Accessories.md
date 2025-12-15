Currently, Doors, Garage Door Openers, Lightbulbs, Locks, Outlets, Switches, Thermostats, Windows, and Window Coverings are supported. If there is a particular device or feature you'd like to see, please [create an issue](https://github.com/mpatfield/homebridge-dummy/issues/new?template=new-issue.md).

All accessories require the following fields to be defined.

| Field | Description |
| ----- | ----------- |
| id | A unique ID to identify this accessory. Changing this value will result in a new accessory. |
| name | The display name for the accessory in HomeKit |
| type | The type of accessory. See the list of currently supported types below. |

If using the config UI, `id` will be auto-generated, so you don't need to define it manually.

Valid values for `type` are:
- `Door`
- `GarageDoorOpener`
- `HumiditySensor`
- `Lightbulb`
- `LockMechanism`
- `Outlet`
- `Switch`
- `TemperatureSensor`
- `Thermostat`
- `Valve`
- `Window`
- `WindowCovering`