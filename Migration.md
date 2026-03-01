## tl;dr

‼️ There have been significant code changes since v0.9, which means you will need to reconfigure HomeKit automations after upgrading.

## Why?

The original Homebridge Dummy is over 10 years old and uses the [Accessory Plugin](https://developers.homebridge.io/#/api/accessory-plugins) architecture, which is now deprecated.

While it still works, Homebridge Dummy has been migrated to use the more modern and robust [Platform Plugins](https://developers.homebridge.io/#/api/platform-plugins) architecture. This makes Homebridge Dummy much easier to maintain and improve, and the latest version already includes many powerful new features.

Unfortunately, there is no built-in way to migrate existing accessory plugins to platform plugins. This means that all accessories will be considered "new" by HomeKit, so any existing automations or room setups will be lost.

## Step-By-Step Instructions

This method will let you keep everything working by running the old version (Homebridge Dummy "Legacy") and the new version (Homebridge Dummy v1.7+) in parallel. That way, you can take advantage of the new features available without disrupting your current setup, and take your time migrating accessories one at a time.

1) Backup your instance of Homebridge! I haven't seen any issues, but backing up is still recommended in case it doesn't work out

2) Make sure that "-K" is enabled in the Homebridge settings, and restart Homebridge if you changed the setting
<img width="80%" alt="image" src="https://github.com/user-attachments/assets/22779919-4b44-428a-b7ac-da49056801d3" />

3) Disable Homebridge Dummy v0.9 through your config UI — you do not need to restart Homebridge after disabling
<img width="80%" src="https://github.com/user-attachments/assets/5b86f1e0-606a-4149-85e9-b37aa11fb5c5" />

4) Install Homebridge Dummy Legacy v0.9.3 — search for "homebridge-dummy-legacy" in the config UI
<img width="80%" src="https://github.com/user-attachments/assets/e7dde4d3-04b5-4bc4-8ccb-20835d6e33db" />

5) Restart Homebridge

🛑 STOP 🛑 — Do a sanity check at this point. Do you still see all your old Homebridge Dummy accessories and associated scenes/automations in the Home app? If so, continue. Otherwise, uninstall Homebridge Dummy Legacy and reenable Homebridge Dummy to get everything working again. Then start the process over.

6) Upgrade Homebridge Dummy to the latest version (v1.7 as of this writing) — DO NOT CONFIGURE YET
7) ⚠️ Restart BOTH Homebridge Service AND Homebridge UI, otherwise you will experience issues with Homebridge Dummy configuration
<img width="80%" src="https://github.com/user-attachments/assets/90a13db0-2a4f-43e5-8323-da0bc718ed08" />

8) Re-enable Homebridge Dummy and Restart Homebridge
<img width="80%" src="https://github.com/user-attachments/assets/41f29a12-6f5f-4db4-82e2-d9f547284738" />

9) Click on the icon to configure the Homebridge Dummy plugin in the Homebridge UI
<img width="80%" src="https://github.com/user-attachments/assets/d6898491-91c9-4628-ad42-e958eacc37dc" />

You are now free to create new accessories as you want in the new Homebridge Dummy and remove them from Homebridge Dummy Legacy as they are replaced. Once you have removed all accessories from Homebridge Dummy Legacy, you may safely uninstall that plugin.

## Problems? Questions?

If you encounter issues, please [create an issue](https://github.com/mpatfield/homebridge-dummy/issues/new?template=new-issue.md) or ask for help on the [Discord](https://discord.gg/K26ceHy9hx) channel.