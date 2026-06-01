You can set up an accessory to execute an arbitrary shell command (e.g., curl) whenever the accessory changes state.

In JSON, this is achieved via the following fields:

| Field | Accessory Type | Description |
| ------| -------------- | ----------- |
| commandOn | HumidifierDehumidifier / Lightbulb / Outlet / StatelessProgrammableSwitch / Switch / Thermostat / Valve | When accessory turns on |
| commandOff | HumidifierDehumidifier / Lightbulb / Outlet / Switch / Thermostat / Valve | When accessory turns off |
| commandLock | LockMechanism | When mechanism is locked |
| commandUnlock | LockMechanism | When mechanism is unlocked |
| commandOpen | Door / GarageDoorOpener / Window / WindowCovering | When accessory is opened |
| commandClose | Door / GarageDoorOpener / Window / WindowCovering | When accessory is closed |
| commandHumidity | HumiditySensor | When humidity changes |
| commandTemperature | TemperatureSensor / Thermostat | When temperature changes |
| commandSync | All | See [below](#sync-command-and-schedule) |
| syncSchedule | All | See [below](#sync-command-and-schedule) |

## Sync Command and Schedule

This feature allows you to keep the value(s) of an accessory synchronized with some external entity.

You can set up a command defined in `commandSync` to run periodically to ensure the Dummy accessory stays synchronized. The frequency with which to run the command is defined by `syncSchedule`.

`commandSync` should return valid JSON with the characteristics and values you'd like to set. For example, to synchronize the state of a `Switch`, the value returned would be:

```json
{ "On": true }
```

You can sync multiple values at once. For example, to synchronize the state and brightness of a `Lightbulb,` the value would be:

```json
{ "On": false, "Brightness": 42 }
```

`syncSchedule` has the format defined [here](https://github.com/mpatfield/homebridge-dummy/wiki/Schedule). You can, for example, schedule sync at set intervals like every 15 minutes, via cron like @hourly or @daily, at specific times of day like sunrise and sunset, and more.

Here is the full list of available commands that can be synchronized:

| Characteristic | Accessory Type | Valid Values |
| -------------- | -------------- | ------------ |
| Brightness | Lightbulb | number between 0-100 |
| CurrentHeatingCoolingState | Thermostat | 0 (OFF), 1 (HEAT), 2 (COOL) |
| CurrentRelativeHumidity | HumidifierDehumidifier / HumiditySensor | number between 0-100 |
| CurrentTemperature | TemperatureSensor / Thermostat | number between -270°C (50°C for Thermostat) and 100°C |
| LockTargetState | LockMechanism | 0 (UNSECURED) or 1 (SECURED) |
| On | HumidifierDehumidifier / Lightbulb / Outlet / Switch / Valve | true or false |
| TargetDoorState | GarageDoorOpener | 0 (OPEN), 2 (CLOSED) |
| TargetHeatingCoolingState | Thermostat | 0 (OFF), 1 (HEAT), 2 (COOL), 3 (AUTO) |
| TargetPosition | Door / Window / WindowCovering | number between 0-100 |
| TargetRelativeHumidity | HumidifierDehumidifier | number between 0-100 |
| TargetTemperature | Thermostat  | number between 10°C and 38°C (or custom set [min/max values](https://github.com/mpatfield/homebridge-dummy/wiki/Additional-Settings)) |