# Controlling FenixSim from MSFSdock

FenixSim planes didn't provide separate SDK as PMDG, but it could be controlled using mobiflight-event-module.

## Configuration
1. Install mobiflight-event-module wasm module folowing instruiction on this page [Mobiflight/WASM variables and events](WASM-variables-and-events)
2. Now you need to configure events.txt file with FenixSim events you need folowing instruction from the same page.
3. Where to find evets?
- [here](https://simionic.net/events.txt) - a lot of Fenix events
- Or in [hubhop](https://hubhop.mobiflight.com/presets/)
4. Where to find and how to display variables?\
You may use L:vars to display Fenix specific variables, find them on hubhop.
5. Adding all of this to MSFSdock:
- events you've added to events.txt - specify with MobiFlight. prefix
- varaibles in L:vars - specify as is

## **!! IMPORTANT NOTE !!**
We faced some strange mobiflight-event-module issue with the very first event not working in events.txt.\
To avoid it, duplicate first event line, then it will work completely fine.

## Example setup procedure for autopilot
Here I briefly explain flow of configuring FenixSim events for autopilot.
1. I took some events for Fenix from this [list](https://simionic.net/events.txt) and compile my events.txt
> events.txt
>>// ===== HEADING =====\
>>//Double first event to cancel out "first event bug".\
>>FNX320_FCU_HEADING_KNOB_DEC#(L:E_FCU_HEADING) -- (>L:E_FCU_HEADING)\
>>FNX320_FCU_HEADING_KNOB_DEC#(L:E_FCU_HEADING) -- (>L:E_FCU_HEADING)\
>>FNX320_FCU_HEADING_KNOB_INC#(L:E_FCU_HEADING) ++ (>L:E_FCU_HEADING)\
>>
>>// ===== SPEED =====\
>>FNX320_FCU_SPEED_KNOB_DEC#(L:E_FCU_SPEED) -- (>L:E_FCU_SPEED)\
>>FNX320_FCU_SPEED_KNOB_INC#(L:E_FCU_SPEED) ++ (>L:E_FCU_SPEED)\
>>
>>// ===== ALTITUDE =====\
>>FNX320_FCU_ALTITUDE_KNOB_DEC#(L:E_FCU_ALTITUDE) -- (>L:E_FCU_ALTITUDE)\
>>FNX320_FCU_ALTITUDE_KNOB_INC#(L:E_FCU_ALTITUDE) ++ (>L:E_FCU_ALTITUDE)\
>>
>>// ===== VERTICAL SPEED =====\
>>FNX320_FCU_VS_KNOB_DEC#(L:E_FCU_VS) -- (>L:E_FCU_VS)\
>>FNX320_FCU_VS_KNOB_INC#(L:E_FCU_VS) ++ (>L:E_FCU_VS)\
>>
>>// ===== QNH / BARO =====\
>>FNX320_FCU_BARO_KNOB_DEC#(L:E_FCU_EFIS1_BARO) -- (>L:E_FCU_EFIS1_BARO)\
>>FNX320_FCU_BARO_KNOB_INC#(L:E_FCU_EFIS1_BARO) ++ (>L:E_FCU_EFIS1_BARO)
2. Now, I want to add Dial action to control autopilot speed, i also need a variable to display set speed, for that I go to hubhop site and look for variable using filters
![alt](imgs/hunhop_fnx.png)
3. Now when I have variable to display and events to send I can configure dial action.
![alt](imgs/msfsdock_fnx.png)

Hope this example will help FenixSim pilots with configuring their actions.