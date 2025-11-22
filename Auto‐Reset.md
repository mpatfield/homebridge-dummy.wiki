`Auto-Reset` lets you automatically return the accessory to its default value. You can do this after a fixed delay, on a repeating interval, at specific times via [cron](https://crontab.guru/), or at dynamic sun-related event times (i.e. sunrise, dusk, etc.)

In JSON, this is achieved via the `autoReset` object.

Valid values for `autoReset.type` are:
- `TIMEOUT`
- `INTERVAL`
- `CRON`
- `SUNRISE`
- `SUNSET`
- `DAWN`
- `DUSK`
- `GOLDEN_HOUR`
- `NIGHT`


| Field | Types | Description |
| ------| ----- | ----------- |
| autoReset.time | `TIMEOUT`/`INTERVAL` | Triggers the accessory after this amount of time |
| autoReset.units | `TIMEOUT`/`INTERVAL` | The time units (`MILLISECONDS`/`SECONDS`/`MINUTES`/`HOURS`) |
| autoReset.random | `TIMEOUT`/`INTERVAL` | If true, time will be randomized with a max value of `autoReset.time` |
| autoReset.cron | `CRON` | `@secondly`, `@minutely`, `@hourly`, `@daily`, `@weekly`, `@weekdays`, `@weekends`, `@monthly`, `@yearly`, or `CUSTOM_CRON` |
| autoReset.cronCustom | `CRON` | Required if `autoReset.cron` is `CUSTOM_CRON` — see [crontab.guru](http://crontab.guru) for help |
| autoReset.offset | `SUNRISE`/`SUNSET`/`DAWN`/ `DUSK`/`GOLDEN_HOUR`/`NIGHT` | Add or subtract this value in minutes from the calculated sun position |
| autoReset.latitude | `SUNRISE`/`SUNSET`/`DAWN`/ `DUSK`/`GOLDEN_HOUR`/`NIGHT` | Required to calculate sun position |
| autoReset.longitude | `SUNRISE`/`SUNSET`/`DAWN`/ `DUSK`/`GOLDEN_HOUR`/`NIGHT` | Required to calculate sun position |