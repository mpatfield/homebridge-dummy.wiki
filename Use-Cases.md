This page describes some interesting uses for Homebridge Dummy. If you have an interesting use case you'd like to add, please [send me a message on Discord](https://discord.com/channels/432663330281226270/1406798847279366214).

## Bypassing HomeKit Automation Security

Do you have a door lock (or another secure device) in your Apple Home? Have you ever tried to create an automation to have the door automatically unlock when you arrive home, only to find out that you have to confirm the request by unlocking your phone? It's annoying, amirite?

With Homebridge Dummy, you can bypass this extra step:

1) Create a switch accessory called, for example, "Unlock Door" in Homebridge Dummy that Auto-Resets after 1 second
2) In the Home app, create an automation — when "Unlock Door" turns on, unlock your physical door lock
3) Create a second automation — when I arrive home, turn on "Unlock Door"

Viola! When you arrive home, your door will unlock automatically without you having to confirm on your iPhone first.

## Automate Non-iPhone Users Arriving/Leaving

Do you have a girlfriend or boyfriend with an Android phone? My first question is, why? My second question is, would you like to automate something in your Apple Home when they arrive or leave?

You can use the [Reachability](https://github.com/mpatfield/homebridge-dummy/wiki/Trigger-Conditions#reachabilitypresence) and use a fixed IP (preferred) or MAC Address to turn on/off a switch when they arrive or leave, and use that switch as the basis for HomeKit automations.

## Limit PS5 Time for your Kids

Sick of hearing, "Can I have just 5 more minutes?" after your kid has been playing Ghost of Yotei for the past 9 hours? If you have a smart switch on the PS5, you can limit the amount of time the switch is allowed to be on. For example, 2 hours per day.

Just create a switch in Homebridge Dummy and use the [Limiter](https://github.com/mpatfield/homebridge-dummy/wiki/Limiter) feature to determine how long the switch can be on. Then you can set up automations in HomeKit to turn off the PS5 once the time limit has been reached.

No more arguments. lol j/k, still plenty of arguments, but at least you can tell them it's out of your hands.