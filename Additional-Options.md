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
| isDimmer | Set to true to enable brightness control |
| fadeOut.type | FIXED — always takes the same amount of time to fade, regardless of brightness<br/>INCREMENTAL - each 1% takes the amount of time defined |
| fadeOut.time | Raw time for fade out |
| fadeOut.units | Time units for fade out (MILLISECONDS / SECONDS / MINUTES / HOURS) |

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