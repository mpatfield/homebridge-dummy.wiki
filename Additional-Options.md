Here are some additional options available:

| Field | Accessory Type | Description |
| ----- | -------------- | ----------- |
| resetOnRestart | All | If true, accessory will return to default state when Homebridge restarts |
| disableLogging | All | If true, state changes will not be logged |
| defaultState | HumidifierDehumidifier / Lightbulb / Outlet / Switch / Valve | 'on' / 'off' |
| defaultBrightness | Lightbulb | If set, the lightbulb will have additional dimmer settings with this default brightness percentage |
| fadeOut | Lightbulb | Transition smoothly instead of abruptly from on to off. Useful for creating a "countdown".<br>Requires `defaultBrightness` and `autoReset` to be defined. |
| defaultLockState | LockMechanism | 'locked' / 'unlocked' |
| defaultPosition | Door / GarageDoorOpener /<br>Window / WindowCovering | 'open' / 'closed' |
| simulateOpenClose | Door / GarageDoorOpener /<br>Window / WindowCovering | When true, opening/closing will be animated instead of immediate |
| temperatureUnits | Thermostat | 'C' / 'F' |
| defaultThermostatState | Thermostat | 'auto' / 'cool' / 'heat' / 'off' |
| validStates | Thermostat | Array of selectable states/modes — 'auto' / 'cool' / 'heat' / 'off' |
| minimumTemperature | Thermostat | Value in `temperatureUnits` |
| maximumTemperature | Thermostat | Value in `temperatureUnits` |
| defaultTemperature | Thermostat | Temperature between min/max in the right `temperatureUnits` |
| humidifierType | HumidifierDehumidifier | 'humidifier' / 'dehumidifier' |
| valveType | Valve | 'generic' / 'faucet' / 'irrigation' / 'shower' |