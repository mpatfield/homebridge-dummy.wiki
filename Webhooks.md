## Webhooks

You can enable webhooks on an accessory by choosing `Enable Webhooks` in the config UI or setting `enableWebook` to `true` in the JSON config.

If at least one accessory has webhooks enabled, then Homebridge Dummy will start a webhook server. The default port is `63743`, e.g., [`http://localhost:63743/`](http://localhost:63743/). Opening that link in a browswer will show you a table of all the currently available webhooks.

<img width="700" src="https://github.com/user-attachments/assets/c9f7f909-476b-4f41-983c-f530c05200d2" />

By default, Homebridge Dummy will use the same SSL settings as Homebridge UI. However, you may override the port, key/cert information, or disable SSL entirely by adding a `webhookConfig` to the top-level Homebridge Dummy config.

```json
"webhookConfig": {
  "port": "number",
  "hostname": "string",
  "disableSSL": "boolean",
  "key": "string",
  "cert": "string",
  "pfx": "string",
  "passphrase": "string"
}
```

Incoming requests must include the `id` of the accessory. The accessory `id` can be found in the plugin JSON config.

You can `get`, `set`, or `sync` the value of the accessory. `set` and `sync` commands require a `value` to set.

Here are the possible characteristics for `get` or `set`/`sync` and their respective valid `value`

| Characteristic | Accessory Type | Valid Values |
| -------------- | -------------- | ------------ |
| Brightness | Lightbulb | number between 0-100 |
| CarbonDioxideDetected | CarbonDioxideSensor| 1 (ABNORMAL), 0 (NORMAL) |
| CarbonMonoxideDetected | CarbonMonoxideSensor| 1 (ABNORMAL), 0 (NORMAL) |
| ContactSensorState | ContactSensor| 1 (NOT_DETECTED/OPEN), 0 (DETECTED/CLOSED) |
| CurrentRelativeHumidity | HumidifierDehumidifier / HumiditySensor | number between 0-100 |
| CurrentHeatingCoolingState | Thermostat | 0 (OFF), 1 (HEAT), 2 (COOL) |
| CurrentTemperature | TemperatureSensor / Thermostat | number between -270°C (50°C for Thermostat) and 100°C |
| LeakDetected | LeakSensor| 1 (DETECTED), 0 (NOT_DETECTED) |
| LockTargetState | LockMechanism | 0 (UNSECURED) or 1 (SECURED) |
| MotionDetected | MotionSensor| true (DETECTED), false (NOT_DETECTED) |
| OccupancyDetected | OccupancySensor| 1 (DETECTED), 0 (NOT_DETECTED) |
| On | HumidifierDehumidifier / Lightbulb / Outlet / Switch / Valve | true or false |
| ProgrammableSwitchEvent | StatelessProgrammableSwitch | 0 (SINGLE_PRESS), 1 (DOUBLE_PRESS), 2 (LONG_PRESS) |
| SmokeDetected | SmokeSensor| 1 (DETECTED), 0 (NOT_DETECTED) |
| TargetDoorState | GarageDoorOpener | 0 (OPEN), 2 (CLOSED) |
| TargetHeatingCoolingState | Thermostat | 0 (OFF), 1 (HEAT), 2 (COOL), 3 (AUTO) |
| TargetPosition | Door / Window / WindowCovering | number between 0-100 |
| TargetRelativeHumidity | HumidifierDehumidifier | number between 0-100 |
| TargetTemperature | Thermostat  | number between 10°C and 38°C (or custom set [min/max values](https://github.com/mpatfield/homebridge-dummy/wiki/Additional-Settings)) |

`sync` is identical to `set` except that no commands are executed. This can be useful for situations where you want to avoid a looping behavior between the dummy accessory and source.

### Using GET Requests

Here is an example to get the on/off state for a switch:

```
http://localhost:63743/?id=ACCESSORY_ID&get=On
```

Returns `{ "value": false }`

And here is an example to set the brightness of a lightbulb:

```
http://localhost:63743/?id=ACCESSORY_ID&set=Brightness&value=42
```

Returns `{ "success": "Accessory Name is on, brightness is 42%" }`

### Using POST Requests

POST requests must be valid JSON. Here is an example of the JSON needed to get the on/off state for a switch:

```json
{
    "id": "ACCESSORY_ID",
    "get": "On"
}
```

Here's how you would call it from the command line:

```
curl -X POST http://localhost:63743/ -H "Content-Type: application/json" -d '{"id": "ACCESSORY_ID", "get": "On" }
```

Here is an example of the JSON needed to set the brightness of a lightbulb:

```json
{
    "id": "ACCESSORY_ID",
    "set": "Brightness",
    "value": 42
}
```

Here's how you would call it from the command line:

```
curl -X POST http://localhost:63743/ -H "Content-Type: application/json" -d '{"id": "ACCESSORY_ID", "set": "Brightness", "value": 42 }'
```