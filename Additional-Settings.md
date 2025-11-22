Here are some additional values that you can change:

| Field | Accessory Type | Available Values |
| ----- | -------------- | ---------------- |
| defaultState | Lightbulb / Outlet / Switch | 'on' / 'off' |
| defaultBrightness | Lightbulb | If set, the lightbulb will have additional dimmer settings with this default brightness percentage |
| fadeOut | Lightbulb | Transition smoothly instead of abruptly from on to off. Requires `defaultBrightness` and `autoReset` to be defined |
| defaultLockState | LockMechanism | 'locked' / 'unlocked' |
| defaultPosition | Door / GarageDoorOpener / Window / WindowCovering | 'open' / 'closed' |
| temperatureUnits | Thermostat | 'C' / 'F' |
| defaultThermostatState | Thermostat | 'auto' / 'cool' / 'heat' / 'off' |
| minimumTemperature | Thermostat | Value in `temperatureUnits` |
| maximumTemperature | Thermostat | Value in `temperatureUnits` |
| defaultTemperature | Thermostat | Temperature between min/max in the right `temperatureUnits` |