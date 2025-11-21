`Schedule` lets you automatically set the accessory to its opposite (non-default) value. You can do this after a fixed delay, on a repeating interval, at specific times via [cron](https://crontab.guru/), or at dynamic sun-related event times (i.e. sunrise, dusk, etc.)

In JSON, this is achieved via the `schedule` object.

| Field | Required? | Types | Description |
| ------| ----------| ----- | ----------- |
| schedule.type | yes | N/A | One of `TIMEOUT`, `INTERVAL`, `CRON`, `SUNRISE`, `SUNSET`, `DAWN`, `DUSK`, `GOLDEN_HOUR`, `NIGHT` |
| schedule.time | no | `TIMEOUT`/`INTERVAL` | Triggers the accessory after this amount of time |
| schedule.units | no | `TIMEOUT`/`INTERVAL` | The time units (`MILLISECONDS`, `SECONDS`, `MINUTES`, or `HOURS`) |
| schedule.random | no | `TIMEOUT`/`INTERVAL` | If true, time will be randomized with a max value of `schedule.time` |
| schedule.cron | no | `CRON` | `@secondly`, `@minutely`, `@hourly`, `@daily`, `@weekly`, `@weekdays`, `@weekends`, `@monthly`, `@yearly`, or `CUSTOM_CRON` |
| schedule.cronCustom | no | `CRON` | Required if `schedule.cron` is `CUSTOM_CRON` — see [crontab.guru](http://crontab.guru) for help |
| schedule.offset | no | `SUNRISE`/`SUNSET`/`DAWN`/ `DUSK`/`GOLDEN_HOUR`/`NIGHT` | Add or subtract this value in minutes from the calculated sun position |
| schedule.latitude | no | `SUNRISE`/`SUNSET`/`DAWN`/ `DUSK`/`GOLDEN_HOUR`/`NIGHT` | Required to calculate sun position |
| schedule.longitude | no | `SUNRISE`/`SUNSET`/`DAWN`/ `DUSK`/`GOLDEN_HOUR`/`NIGHT` | Required to calculate sun position |
