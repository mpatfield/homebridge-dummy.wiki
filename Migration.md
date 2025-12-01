## tl;dr

‼️ There are significant code changes between v0.9 and v1.0, which means you will need to reconfigure HomeKit automations after upgrading. Homebridge Dummy will try to help migrate old accessories.

## Why?

The original Homebridge Dummy was written almost 10 years ago and uses the now-deprecated [Accessory Plugin](https://developers.homebridge.io/#/api/accessory-plugins) architecture.

While this still works okay for now, migrating the code to use [Platform Plugins](https://developers.homebridge.io/#/api/platform-plugins) will future-proof Homebridge Dummy and allow for more modern and robust design patterns.

The architecture used in v1.0 will make it much easier to improve and extend this plugin going forward, and already includes several new features.

Unfortunately, there is no built-in way to migrate existing accessory plugins to platform plugins. This means that all accessories will be considered "new" by HomeKit, so any existing automations or room setups will be lost.

## Migrating All At Once

Best for situations where you only have a few Homebridge Dummy accessories and HomeKit scenes/automations. This is the simpler method, but it has the major drawback that you will lose all prior scenes and automations attached to Homebridge Dummy accessories and will need to set them up again.

1) Update Homebridge Dummy to the latest version
2) ⚠️ Restart BOTH Homebridge Service AND Homebridge UI, otherwise you will experience issues with Homebridge Dummy configuration
<img width="80%" src="https://github.com/user-attachments/assets/90a13db0-2a4f-43e5-8323-da0bc718ed08" />

3) Click on the icon to configure the Homebridge Dummy plugin in the Homebridge UI
4) When asked if you are upgrading from a prior version, click "Yes", then click the button to migrate accessories "Automatically"
<img width="80%" src="https://github.com/user-attachments/assets/b6763753-48cd-4cd6-8bcf-6c0a3a4c31de" />

5) Restart Homebridge, and your accessories will be migrated

Important Notes:
* ⚠️ If you are using child bridges with v0.9, you may need to restart Homebridge _twice_ for migrated accessories to show up correctly
* You may safely ignore any "No plugin was found…" errors you see in the Homebridge logs — these should go away after a few Homebridge restarts
* The first thing the migration flow does is create a backup called `config.json.bak` in your Homebridge directory — if all else fails, you can replace your `config.json` with the backup and downgrade to Homebridge Dummy v0.9 to restore your previous accessories

## Migrating Gradually

If you have a lot of Homebridge Dummy accessories or HomeKit scenes/automations, this method will let you keep everything working by running the old version (Homebridge Dummy "Legacy") and the new version (Homebridge Dummy v1.5+) in parallel. That way, you can take advantage of the new features available without disrupting your current setup, and take your time migrating accessories one at a time.

1) Backup your instance of Homebridge! This process is a bit experimental, so backing up is recommended in case it doesn't work out
2) Make sure that "-K" is enabled settings, and restart Homebridge if you changed the setting
<img width="80%" alt="image" src="https://github.com/user-attachments/assets/22779919-4b44-428a-b7ac-da49056801d3" />

3) Disable Homebridge Dummy through your config UI — you do not need to restart Homebridge after disabling
<img width="80%" src="https://github.com/user-attachments/assets/5b86f1e0-606a-4149-85e9-b37aa11fb5c5" />

4) Install Homebridge Dummy Legacy v0.9.3 — search for "homebridge-dummy-legacy" in the config UI
<img width="80%" src="https://github.com/user-attachments/assets/e7dde4d3-04b5-4bc4-8ccb-20835d6e33db" />

5) Restart Homebridge

🛑 STOP 🛑 — Do a sanity check at this point. Do you still see all your old Homebridge Dummy accessories and associated scenes/automations in the Home app? If so, continue. Otherwise, uninstall Homebridge Dummy Legacy and reenable Homebridge Dummy. Then start the process over.

6) Upgrade Homebridge Dummy to the latest version (v1.5 as of this writing) — DO NOT CONFIGURE YET
7) ⚠️ Restart BOTH Homebridge Service AND Homebridge UI, otherwise you will experience issues with Homebridge Dummy configuration
<img width="80%" src="https://github.com/user-attachments/assets/90a13db0-2a4f-43e5-8323-da0bc718ed08" />

8) Re-enable Homebridge Dummy and Restart Homebridge
<img width="80%" src="https://github.com/user-attachments/assets/41f29a12-6f5f-4db4-82e2-d9f547284738" />

9) Click on the icon to configure the Homebridge Dummy plugin in the Homebridge UI
<img width="80%" src="https://github.com/user-attachments/assets/d6898491-91c9-4628-ad42-e958eacc37dc" />

10) Either choose "No" when asked if you are updating from a prior version, or "Manually" when asked how you'd like to migrate — DO NOT choose "Automatically"
<img width="80%" src="https://github.com/user-attachments/assets/2b2cf972-e81c-4d68-9be7-cd8472914f94" />

You are now free to create new accessories as you want in the new Homebridge Dummy and remove them from Homebridge Dummy Legacy as they are replaced. Once you have removed all accessories from Homebridge Dummy Legacy, you may safely uninstall that plugin.

⚠️ Please let me know if this flow works for you by dropping a note in the [Discord](https://discord.com/channels/432663330281226270/1406798847279366214) channel so I can remove the "experimental" verbage.

## Problems? Questions?

If you see "Sorry, something went wrong with the accessory migration" or encounter other issues, please [create an issue](https://github.com/mpatfield/homebridge-dummy/issues/new?template=new-issue.md).

You may also ask for help on the [Discord](https://discord.com/channels/432663330281226270/1406798847279366214) channel.