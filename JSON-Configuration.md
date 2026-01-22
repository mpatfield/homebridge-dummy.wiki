Using the Homebridge Config UI is the easiest way to set up this plugin. However, if you wish to do things manually, then you will need to add the following to your Homebridge `config.json`:

```json
{
    "name": "Homebridge Dummy",
    "accessories": [
        {
            "id": "string",
            "name": "string",
            "type": "string",
            "groupName": "string",
            "schedule": {
                "type": "string",
                "time": "number",
                "units": "string",
                "random": "boolean",
                "cron": "string",
                "offset": "number",
                "latitude": "number",
                "longitude": "number"
            },
            "autoReset": {
                "type": "string",
                "time": "number",
                "units": "string",
                "random": "boolean",
                "cron": "string",
                "offset": "number",
                "latitude": "number",
                "longitude": "number"
            },
            "sensor": {
                "type": "string",
                "timerControlled": "boolean"
            },
            "limiter": {
                "id": "string",
                "limit": "string",
                "units": "string",
                "period": "string",
            },
            "conditions": {
                "operator": "string",
                "operands" [
                    {
                        "accessoryId": "string",
                        "accessoryState": "string",
                        "pattern": "string",
                        "pingHost": "string",
                        "pingAvailability": "string"
                        "pingInterval": "number",
                        "pingUnits": "string"
                    }
                    …
                ]
            },
            "temperatureUnits": "string",
            "defaultState": "string",
            "defaultBrightness": "number",
            "fadeOut": "boolean",
            "defaultLockState": "string",
            "defaultPosition": "string",
            "defaultThermostatState": "string",
            "defaultTemperature": "number",
            "minimumTemperature": "number",
            "maximumTemperature": "number",
            "valveType": "string",
            "commandHumidity": "string",
            "commandOn": "string",
            "commandOff": "string",
            "commandLock": "string",
            "commandUnlock": "string",
            "commandOpen": "string",
            "commandClose": "string",
            "commandTemperature": "string",
            "enableWebook": "boolean",
            "resetOnRestart": "boolean",
            "disableLogging": "boolean",
            "enableHistory": "boolean",
        }
        …
    ],
    "platform": "HomebridgeDummy",
    "verbose": "boolean",
    "webhookPort": "number",
}
```