This feature lets you receive custom push notifications when specific Dummy switches are enabled or disabled.

There are currently two supported apps: [Pingie Notify!](https://notify.pingie.com/) and [Pushover](https://pushover.net/)

## Pingie Notify!

<img width="400" src="https://github.com/user-attachments/assets/79d54682-82fe-4727-80dd-1e96481c42a6" /><br/>

> [!NOTE]
> This is the recommended option because it's completely free and doesn't require any account creation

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

<img width="400" src="https://github.com/user-attachments/assets/9c76be5e-f4db-4a0e-8ea4-67b657131312" /><br/>

> [!NOTE]
> Monthly Pushover notification limits are shared across all Dummy users unless you provide your own App Token. Please consider using your own App Token if you expect many notifications.

[Install](https://apps.apple.com/us/app/pushover-notifications/id506088175) the Pushover Notifications app, create an account (or log in), and find your "Pushover User Key".

<img width="200" src="https://github.com/user-attachments/assets/2b3521b5-ebd0-495e-b3e0-33f04be9de04" />
<img width="200" src="https://github.com/user-attachments/assets/ef96d1af-d368-4ab1-98f3-9cea8cd58ffd" />
<img width="200" src="https://github.com/user-attachments/assets/6ef8d0f5-1a19-40d4-b0dd-b646371860a8" />
<img width="200" src="https://github.com/user-attachments/assets/f04033f7-03b4-416f-bc94-b0a38066ab07" />
<img width="200" src="https://github.com/user-attachments/assets/6a4aba66-fa7c-49a6-b4af-993ff51c2fd8" />
<br/><br/>
You will use the "Pushover User Key" as the "Token" in the Homebridge Dummy config settings inin the `Notification` section.
<br/><br/>

## JSON Configuration 

| Field | API | Required | Description |
| ----- | --- | -------- | ----------- |
| notification.api | ALL | yes | [`PINGIE_NOTIFY`](https://notify.pingie.com/) or [`PUSHOVER`](https://pushover.net/) |
| notification.token | ALL | yes | - Pingie Notify: API authentication token from app settings<br/>- Pushover: "User Key" from app settings |
| notification.id | PINGIE_NOTIFY<br/>PUSHOVER | yes<br/>no | Device (e.g., "ABC12345") or Group ID (starts with "GRP", e.g., "GRPFAMILY")<br/>Optionally provide your own API Token |
| notification.title<br/>notification.resetTitle | ALL | no | Notification title that appears above the text, e.g., "Alert", "Reminder", "System Status" for when accessory is triggered or reset, respectively |
| notification.text<br/>notification.resetText | ALL | yes | The main notification message content for when the accessory is triggered or reset, respectively<br/>At least one of `text` or `resetText` must be defined |
| notification.groupType | PINGIE_NOTIFY | no | Threading identifier for controlling how notifications are grouped<br/>- "all": Send to all devices in group<br/>- "any": Send to any available device<br/>- Custom string: Groups notifications together (e.g., "security", "doorbell", "alerts") |
| notification.iconURL | PINGIE_NOTIFY | no | URL to custom icon image — must be HTTPS and publicly accessible (recommended 512x512px PNG or JPEG)<br/>Custom icons may be hosted at [notifyicons.pingie.com](https://notifyicons.pingie.com/) |