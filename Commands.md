You can set up an accessory to execute an arbitrary shell command (e.g. curl) whenever the accessory changes state.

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
| commandSync | All | See [below](#sync-command-and-sync-schedule) |
| syncSchedule | All | See [below](#sync-command-and-sync-schedule) |

## Sync Command and Sync Schedule

WIP