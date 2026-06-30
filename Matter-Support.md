Before getting started with Matter on Homebridge Dummy, please be sure you have read the general [Homebridge Matter Support](https://github.com/homebridge/homebridge#matter-support) requirements and limitations.

### Important Notes
- Matter is still a beta feature in Homebridge, so you may encounter issues
- Matter requires Homebridge v2.0 and Homebridge Dummy v2.0.0 or later
- You must `Enable` Matter on the bridge that is running Homebridge Dummy
- ⚠️ If you change a Homebridge Dummy accessory Protocol from `HomeKit` to `Matter` (or vice versa), you will have to set up any Scenes or Automations again for that accessory

### Supported Accessories

Here is the list of accessory types that currently support Matter:
- `Lightbulb`
- `Outlet`
- `Switch`

I can add other accessory types as needed, but it's labor-intensive. Please consider whether the currently supported accessory types can support your use case. If not, please leave a comment on [this ticket](https://github.com/mpatfield/homebridge-dummy/issues/407).

### Supported Features

The following features *should* all work with Matter accessories, but not everything has been completely tested:
- [Schedule](https://github.com/mpatfield/homebridge-dummy/wiki/Schedule)
- [Auto-Reset](https://github.com/mpatfield/homebridge-dummy/wiki/Auto%E2%80%90Reset)
- [Push Notifications](https://github.com/mpatfield/homebridge-dummy/wiki/Push-Notification)
- [Limiter](https://github.com/mpatfield/homebridge-dummy/wiki/Limiter)
- [Trigger Conditions](https://github.com/mpatfield/homebridge-dummy/wiki/Trigger-Conditions)
- [Commands](https://github.com/mpatfield/homebridge-dummy/wiki/Commands)
- [Webhooks](https://github.com/mpatfield/homebridge-dummy/wiki/Webhooks)

### Unsupported Features

The following features are currently not supported, but could theoretically be added if there is a strong use case:
- [Sensors](https://github.com/mpatfield/homebridge-dummy/wiki/Sensors)
- [Groups](https://github.com/mpatfield/homebridge-dummy/wiki/Groups)
- [History](https://github.com/mpatfield/homebridge-dummy/wiki/Eve-App-Support)
    - It's not possible to support History, given that the Eve app uses the HomeKit protocol