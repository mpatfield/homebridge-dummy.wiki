WIP

| Field | Required | Description |
| ------| -------- | ----------- |
| notification.api| yes | Currently only [`PINGIE_NOTIFY`](https://notify.pingie.com/) is supported |
| notification.token| yes | API authentication token from the Notify app settings |
| notification.id| yes | Device (e.g., "ABC12345") or Group ID (starts with "GRP", e.g., "GRPFAMILY") |
| notification.title| no | Notification title that appears above the text, e.g., "Alert", "Reminder", "System Status" (max 250 characters) |
| notification.text | yes | The main notification message content (max 10,000 characters) |
| notification.groupType | no | Threading identifier for controlling how notifications are grouped<br/>- "all": Send to all devices in group<br/>- "any": Send to any available device<br/>- Custom string: Groups notifications together (e.g., "security", "doorbell", "alerts") |
| notification.iconURL | no | URL to custom icon image — must be HTTPS and publicly accessible (recommended 512x512px PNG or JPEG) |