# ARMATAK

![ARMATAK FRAME LOGO](https://media.githubusercontent.com/media/valmojr/armatak/main/picture.png)

ARMATAK is an Arma 3 addon that bridges live game data into the TAK ecosystem.

It supports three main workflows:

- client-side EUD integration, where a player's ATAK device follows their in-game position
- server-side CoT routing, where an Arma mission or dedicated server publishes entities directly to a TAK-compatible server
- UAS integration, where Arma 3 UAVs appear in ATAK UAS Tool over MAVLink/UDP with video metadata, camera telemetry and basic command handling

## What It Can Do

- Send unit, vehicle, pointer and marker CoT from Arma 3 to TAK.
- Mirror Arma session data into ATAK, WinTAK or other TAK-compatible clients.
- Publish through either legacy TCP or authenticated TAK mTLS.
- Advertise controlled Arma 3 UAVs to ATAK UAS Tool over MAVLink/UDP.
- Expose UAV callsign, home position, battery percentage, landed state, FPV/turret cameras, SPI/POI support and video stream URI to ATAK.
- Receive supported UAS Tool actions and translate them into Arma 3 UAV behavior through engine state, movement commands and waypoints.

## Main Guides

- [Mission Maker Guide](./Arma-3-Mission-Maker-Guide)
- [Mission Maker Function Reference](./Mission-Maker-Function-Reference)
- [Player Guide](./Arma-3-Players-Guide)
- [UAS Guide](./UAS-Tools-Guide)
- [Video Streaming Guide](./Video-Streaming-Guide)

## Get in Touch

[Join the Discord Server for ARMATAK!](https://discord.gg/svK64PCycU)

![Get Real](https://raw.githubusercontent.com/valmojr/armatak/refs/heads/main/media/delta_larp.jpg)
