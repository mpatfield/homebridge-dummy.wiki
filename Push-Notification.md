This feature lets you receive custom push notifications when specific Dummy switches are turned on or off.

<img width="400" src="https://github.com/user-attachments/assets/79d54682-82fe-4727-80dd-1e96481c42a6" /><br/>

To get started, [install](https://apps.apple.com/us/app/notify-web-script-notifier/id6748288936) the Notify! app ([notify.pingie.com](https://notify.pingie.com/)) on your mobile device and find your "Device ID" and "Token".
<br/><br/>
<img width="200" src="https://github.com/user-attachments/assets/46642460-fd7b-440d-b545-c88e922004c5" />
<img width="200" src="https://github.com/user-attachments/assets/b39358a4-8763-4bd1-96a1-aa32192fd074" />
<img width="200" src="https://github.com/user-attachments/assets/8393532e-b2be-4621-9f4e-805a31bcdd21" />
<img width="200" src="https://github.com/user-attachments/assets/a7abbfec-7cdf-46c2-bf70-926db8a72557" />
<img width="200" src="https://github.com/user-attachments/assets/1ee2a487-725a-4553-a32b-ae412cdd5327" />
<br/><br/>
You will use the "Token" and "Device ID" you collected above in Homebridge Dummy config settings in the `Notification` section.
<br/><br/>
| Field | Required | Description |
| ------| -------- | ----------- |
| notification.api| yes | Currently only [`PINGIE_NOTIFY`](https://notify.pingie.com/) is supported |
| notification.token| yes | API authentication token from the Notify app settings |
| notification.id| yes | Device (e.g., "ABC12345") or Group ID (starts with "GRP", e.g., "GRPFAMILY") |
| notification.title| no | Notification title that appears above the text, e.g., "Alert", "Reminder", "System Status" (max 250 characters) |
| notification.text | yes | The main notification message content (max 10,000 characters) |
| notification.groupType | no | Threading identifier for controlling how notifications are grouped<br/>- "all": Send to all devices in group<br/>- "any": Send to any available device<br/>- Custom string: Groups notifications together (e.g., "security", "doorbell", "alerts") |
| notification.iconURL | no | URL to custom icon image — must be HTTPS and publicly accessible (recommended 512x512px PNG or JPEG)<br/>Custom icons may be hosted at [notifyicons.pingie.com](https://notifyicons.pingie.com/) |