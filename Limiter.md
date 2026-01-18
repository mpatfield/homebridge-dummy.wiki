`Limiter` lets you restrict the total time this accessory can be set to its opposite (non-default) value, for each specified period

In JSON, this is achieved via the `limiter` object.

| Field | Required? | Description |
| ------| --------- | ----------- |
| limiter.limit | yes | Sets the limit to this amount of time |
| limiter.units | yes | The time units (MILLISECONDS / SECONDS / MINUTES / HOURS )  |
| limiter.period | yes | How frequently the limit is reset (HOUR / DAY / WEEK / MONTH)<br>`HOUR` is reset at X:00:00, `DAY` at local midnight, `WEEK` on Monday, and `MONTH` on the 1st day. |
| limiter.resetOnRestart | no | If set to `true`, the cached limit will be reset on Homebridge restart |