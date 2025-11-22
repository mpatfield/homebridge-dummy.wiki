`Schedule` lets you automatically set the accessory to its opposite (non-default) value. You can do this after a fixed delay, on a repeating interval, at specific times via [cron](https://crontab.guru/), or at dynamic sun-related event times (i.e. sunrise, dusk, etc.)

In JSON, this is achieved via the `schedule` object.

Valid values for `schedule.type` are:
- `TIMEOUT`
- `INTERVAL`
- `CRON`
- `SUNRISE`
- `SUNSET`
- `DAWN`
- `DUSK`
- `GOLDEN_HOUR`
- `NIGHT`

These are the other required fields based on the type:

| Field | Type | Description |
| ------| ----- | ----------- |
| schedule.time | `TIMEOUT`/`INTERVAL` | Triggers the accessory after this amount of time |
| schedule.units | `TIMEOUT`/`INTERVAL` | The time units (`MILLISECONDS`/`SECONDS`/`MINUTES`/`HOURS`) |
| schedule.random | `TIMEOUT`/`INTERVAL` | If true, time will be randomized with a max value of `schedule.time` |
| schedule.cron | `CRON` | `@secondly`, `@minutely`, `@hourly`, `@daily`, `@weekly`, `@weekdays`, `@weekends`, `@monthly`, `@yearly`, or `CUSTOM_CRON` |
| schedule.cronCustom | `CRON` | Required if `schedule.cron` is `CUSTOM_CRON` — see [crontab.guru](http://crontab.guru) for help |
| schedule.offset | `SUNRISE`/`SUNSET`/`DAWN`/ `DUSK`/`GOLDEN_HOUR`/`NIGHT` | Add or subtract this value in minutes from the calculated sun position |
| schedule.latitude | `SUNRISE`/`SUNSET`/`DAWN`/ `DUSK`/`GOLDEN_HOUR`/`NIGHT` | Required to calculate sun position |
| schedule.longitude | `SUNRISE`/`SUNSET`/`DAWN`/ `DUSK`/`GOLDEN_HOUR`/`NIGHT` | Required to calculate sun position |


