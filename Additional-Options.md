### All Accessories

| Field | Description |
| ----- | ----------- |
| resetOnRestart | If true, accessory will return to default state when Homebridge restarts |
| disableLogging | If true, state changes will not be logged |


### Door / GarageDoorOpener / Window / WindowCovering

| Field | Description |
| ----- | ----------- |
| defaultPosition | 'open' / 'closed' |
| simulation.enabled | If true, opening/closing will be animated instead of immediate 
| simulation.time | Optional raw time for simulation (default = 15) |
| simulation.units | Optional time units for simulation (default = `SECONDS`) |


### HumidifierDehumidifier

| Field | Description |
| ----- | ----------- |
| humidifierType | 'humidifier' / 'dehumidifier' |


### HumidifierDehumidifier / Lightbulb / Outlet / Switch / Valve

| Field | Description |
| ----- | ----------- |
| defaultState | 'on' / 'off' |


### Lightbulb

| Field | Description |
| ----- | ----------- |
| defaultBrightness | If set, the lightbulb will have additional dimmer settings with this default brightness percentage |
| fadeOut | Transition smoothly instead of abruptly from on to off. Useful for creating a "countdown".<br>Requires `defaultBrightness` and `autoReset` to be defined. |


### LockMechanism

| Field | Description |
| ----- | ----------- |
| defaultLockState | 'locked' / 'unlocked' |


### Thermostat

| Field | Description |
| ----- | ----------- |
| temperatureUnits | 'C' / 'F' |
| defaultThermostatState | 'auto' / 'cool' / 'heat' / 'off' |
| validStates | Array of selectable states/modes — 'auto' / 'cool' / 'heat' / 'off' |
| minimumTemperature | Value in `temperatureUnits` |
| maximumTemperature | Value in `temperatureUnits` |
| defaultTemperature | Temperature between min/max in the right `temperatureUnits` |


### Valve
| Field | Description |
| ----- | ----------- |
| valveType | 'generic' / 'faucet' / 'irrigation' / 'shower' |