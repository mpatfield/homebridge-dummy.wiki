You can `Group` multiple accessories so that they show as a single accessory in the Home app.

⚠️ Note that adding/removing/changing the group name will require you to reconfigure any HomeKit scenes or automations using those accessories.

Here is a simple example where two outlets are grouped into a power strip.

<img width="295" height="597" alt="image" src="https://github.com/user-attachments/assets/2d6ab2f9-339a-41e3-95fd-775ae70c3acc" />

This is achieved in JSON using the `groupName` field. All items sharing the same group name will be grouped.

```json
{
    "name": "Homebridge Dummy",
    "accessories": [
        {
            "name": "Outlet 1",
            "type": "Outlet",
            "groupName": "Powerstrip",
            "id": "1fc1ae1e-5a60-446c-8d0e-a7043f3af455"
        },
        {
            "name": "Outlet 2",
            "type": "Outlet",
            "groupName": "Powerstrip",
            "id": "72685938-5857-4064-9b1b-4dc37ef1af63"
        }
    ],
    "platform": "HomebridgeDummy"
}
```