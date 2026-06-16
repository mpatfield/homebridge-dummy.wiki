This feature lets you receive custom push notifications when specific Dummy switches are turned on or off.

<img width="400" src="https://github.com/user-attachments/assets/79d54682-82fe-4727-80dd-1e96481c42a6" /><br/>

## Pingie Notify!

[Install](https://apps.apple.com/us/app/notify-web-script-notifier/id6748288936) the Notify! app ([notify.pingie.com](https://notify.pingie.com/)) on your mobile device and find your "Device ID" and "Token".
<br/><br/>
<img width="200" src="https://github.com/user-attachments/assets/46642460-fd7b-440d-b545-c88e922004c5" />
<img width="200" src="https://github.com/user-attachments/assets/b39358a4-8763-4bd1-96a1-aa32192fd074" />
<img width="200" src="https://github.com/user-attachments/assets/8393532e-b2be-4621-9f4e-805a31bcdd21" />
<img width="200" src="https://github.com/user-attachments/assets/a7abbfec-7cdf-46c2-bf70-926db8a72557" />
<img width="200" src="https://github.com/user-attachments/assets/1ee2a487-725a-4553-a32b-ae412cdd5327" />
<br/><br/>
You will use the "Token" and "Device ID" you collected above in Homebridge Dummy config settings in the `Notification` section.
<br/><br/>

## Pushover

> [!NOTE]
> We share a limited number of monthly Pushover notifications across all Dummy users, so please don't overuse this!

[Install](https://apps.apple.com/us/app/pushover-notifications/id506088175) the Pushover Notifications app and create an account.

Copy the "Pushover User Key" from the Settings screen and enter this as the "Token" in the Homebridge Dummy config settings under the `Notification` section.

## Available Fields

| Field | API | Required | Description |
| ----- | --- | -------- | ----------- |
| notification.api | ALL | yes | [`PINGIE_NOTIFY`](https://notify.pingie.com/) or [`PUSHOVER`](https://pushover.net/) |
| notification.token | ALL | yes | - Pingie Notify: API authentication token from app settings<br/>- Pushover: User Key from app settings |
| notification.id | PINGIE_NOTIFY | yes | Device (e.g., "ABC12345") or Group ID (starts with "GRP", e.g., "GRPFAMILY") |
| notification.title | ALL | no | Notification title that appears above the text, e.g., "Alert", "Reminder", "System Status" |
| notification.text | ALL | yes | The main notification message content |
| notification.groupType | PINGIE_NOTIFY | no | Threading identifier for controlling how notifications are grouped<br/>- "all": Send to all devices in group<br/>- "any": Send to any available device<br/>- Custom string: Groups notifications together (e.g., "security", "doorbell", "alerts") |
| notification.iconURL | PINGIE_NOTIFY | no | URL to custom icon image — must be HTTPS and publicly accessible (recommended 512x512px PNG or JPEG)<br/>Custom icons may be hosted at [notifyicons.pingie.com](https://notifyicons.pingie.com/) |