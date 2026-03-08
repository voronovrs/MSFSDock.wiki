# Mobiflight/WASM event module

MSFSDock plugin can use events from Mobiflight event module. This module will allow you to interact with complex or nonstandard plane systems (like autopilots, efis, fmc etc.) and also nondefault planes.

## Installing WASM module
1. Install Mobiflight event using this instruction [Install](https://docs.mobiflight.com/guides/wasm-module/wasm-manual-install/). Note, you can install WASM module directly from Mobiflight app, there is an option for that in app menu.
2. After installing WASM module you may remove Mobiflight itself if you don't need it, MSFSDock plugin didn't use it.

## Configuring WASM module
1. Add events.txt file in your community folder path mobiflight-event-module/modules/events.txt
2. Add events you need in this file, for example:
> //Microsoft/737 Max 2024/Efis
> EFIS_ARPT_1_PUSH#(>B:EFIS_ARPT_1_PUSH)
> EFIS_BARO_1_Dec#1 (>B:EFIS_BARO_1_Dec)
> EFIS_BARO_1_Inc#1 (>B:EFIS_BARO_1_Inc)
3. Save file. Now you need to specify event.txt file size in bytes in mobiflight-event-module/layout.json for it to properly load, for example
>     {
>       "path": "modules/events.txt",
>       "size": 11766,
>       "date": 133340101291945665
>     },
4. Now run sim, after loading to menu check in console (~) that there were no errors in loading WASM module.

## Where to find events
Try searching [here](https://simionic.net/events.txt)
Or in [hubhop](https://hubhop.mobiflight.com/presets/)

## Using WASM in MSFSDock
To use WASM events in  MSFSDock after proper module configuration, specify event you want to trigger in action with MobiFlight. prefix, for example:
> (Asobo 737Max8)
> Toggle VNAV - MobiFlight.FCC_VNAV_PUSH
> Toggle Alt Hold - MobiFlight.FCC_ALT_HLD_PUSH
