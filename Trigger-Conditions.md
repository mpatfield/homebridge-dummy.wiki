You can trigger an accessory whenever a set of conditions is satisfied.

There are two logical operators to trigger the target accessory when all (`AND`) or any (`OR`) of a set of conditions are satisfied. You may have an arbitrarily long list of conditions, and they are checked in order.

- `conditions.operator` - `AND` to trigger when ALL conditions are satisfied, `OR` to trigger when ANY conditions are satisfied
- `conditions.operands` - A list of conditions as defined below

### Accessory Triggers

You can trigger an accessory when one or more other Homebridge Dummy accessories change state using the `ACCESSORY` operand type.

If `autoReset` is defined, the accessory will stay in its triggered state until the `autoReset` occurs. If `autoReset` is not defined, then the accessory will immediately return to its default setting as soon as the conditions are no longer satisfied.

Note that due to limitations of HomeKit and Homebridge, it is only possible to check the states of other Homebridge Dummy accessories. One workaround for non-Dummy accessories is to set up duplicate accessories in Homebridge Dummy and use Automation to mirror the states. For example, if I have a physical door lock I want to "watch", then I can set up a `LockMechanism` accessory in Homebridge Dummy and create two automations to change the state of my dummy lock whenever the physical door lock is unlocked or locked.

- `type` - `ACCESSORY`
- `accessoryId` - The id of the accessory to watch for state changes
- `accessoryState` - The desired accessory state to make this condition true, e.g., "on", "off", "open", "closed", "locked", "unlocked"

### Log Watcher

Another workaround to the above limitation is to use the `LOG` operand type, which will watch the Homebridge log for the specified string or regex.

`LOG` based conditions are stateless triggers. If it is the only condition or the conditions `operator` is `OR`, then it will fire immediately. If there are other `AND` conditions, then it will not fire unless all other conditions are satisfied.

For example, if I have a `LOG` condition "A" and an `ACCESSORY` condition "B" for when "B" is turned "On", then if "B" is "Off" and the pattern is found in the log, "A" will not trigger.

Note that `LOG` triggers are not instantaneous and may take several seconds to fire.

- `type` - `LOG`
- `pattern` - a literal string or regex to watch for

### Reachability/Presence

There is also a `PING` operand type that allows you to set the state based on the reachability/presence of a particular `pingHost`.

- `type` - `PING`
- `pingHost` - the host to ping, e.g. `192.168.0.1` or `example.com` or `aa:11:bb:22:cc:33`
- `pingAvailability` - Indicates whether being `AVAILABLE` or `NOT_AVAILABLE` satisfies the condition
- `checkInterval` - The raw interval to check the reachability of the above host (default 60 seconds)
- `checkUnits` - The units to use for the interval above

This can be particularly useful for triggering events based on joining or leaving your local network.

If you want to use this for "arriving" or "leaving" a location, it is not recommended to use a single presence accessory for both. This is because a device such as a phone can connect and disconnect frequently from the network when the screen is off, so the switch will toggle back and forth.

Instead, it's recommended to choose one and use `autoReset`.

```json
{
    "id": "a52da73e-f854-4a57-b90d-6ba14d8f1d72",
    "name": "Home",
    "type": "Switch",
    "autoReset": {
        "type": "TIMEOUT",
        "time": 10,
        "units": "MINUTES",
        "random": false
    },
    "conditions": {
        "operator": "and",
        "operands": [
            {
                "type": "PING",
                "pingHost": "192.168.1.42",
                "pingAvailability": "AVAILABLE",
                "checkInterval": 15,
                "checkUnits": "SECONDS"
            }
        ]
    }
}
```

The above example will check every 15 seconds to see if your device is on your network. You can use this to trigger an event soon after you join your network. The switch will only turn off when the device hasn't connected within 10 minutes.

To trigger an event soon after you leave the network, create a duplicate accessory with `"pingAvailability": "NOT_AVAILABLE"`.

Note that while MAC Addresses are supported, it is a much more network-intensive operation. It is preferred to use a fixed IP address where possible for best performance.